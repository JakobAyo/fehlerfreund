---
title: Linux desktop integration
summary: Hotkey, primary selection, on-demand Quickshell UI and Python check command on Hyprland, plus the JSON result contract between them.
status: draft
updated: 2026-12-10
---

# Linux desktop integration

What the user sees: [check-and-correction-view](../product/check-and-correction-view.md). Decisions behind it: [0006 explicit hotkey](../decisions/0006-check-text-only-on-an-explicit-hotkey.md), [0007 standalone Quickshell](../decisions/0007-build-the-linux-ui-as-a-standalone-quickshell-config.md).

## Scope of this design

This design covers the desktop side: hotkeys, reading the text, the Quickshell UI, colors, and the interface to the Python command. It is built and tested against a **stand-in `fehlerfreund` command** that follows the result contract below and returns sample results. The real pipeline (gate and mentor prompts, model and config choices, the curated link list, the language of the explanations, the database changes) gets its own design and replaces the stand-in without changing the UI.

## Target environment

Arch Linux, Hyprland (Lua config in `~/.config/hypr/`), Wayland, DankMaterialShell as the everyday shell. Fehlerfreund does not depend on DMS. It depends on `quickshell`, `wl-clipboard`, Python and network access to OpenRouter. Colors come from wallust.

## Goals

- Check selected text on a hotkey and show the result as a toast, then as a floating window on request ([product view](../product/check-and-correction-view.md)).
- Nothing runs between checks. No daemon, no listener, no keystroke capture.
- Keep all logic in a Python command, so a later Windows UI can reuse it.
- Record every check in the local database ([0005](../decisions/0005-record-usage-and-cost-in-a-local-sqlite-database.md)).

## Non-goals

- A DMS plugin or any DMS-specific code.
- A Windows UI. That comes later, on top of the same command.
- History or review screens.
- Typing into or modifying other applications' windows.

## Anti-goals

These would count as failures even if everything else works:

- Anything that reads text without the user pressing the hotkey.
- The toast taking keyboard focus while the user is typing.
- Overwriting the user's clipboard without the user clicking "Copy corrected".

## Approaches considered

| Approach | Trade-off | Outcome |
|---|---|---|
| DMS plugin (QML) + Python command | Native DMS look and theme, but tied to DMS and its plugin API | Rejected: user does not want to depend on DMS |
| **Standalone Quickshell config + Python command** | Same QML toolkit, independent of DMS, can run on demand; must load its own theme colors | **Chosen** ([0007](../decisions/0007-build-the-linux-ui-as-a-standalone-quickshell-config.md)) |
| Python app with PySide6 window | Same code on Windows, but does not match the desktop and needs Hyprland rules to float | Rejected |
| Local web page in an app-mode browser window | Easy styling, but slow to open and heavy for a quick check | Rejected |

## Components

```
Super+G ──► fehlerfreund-ui check   (launcher script)
               │ 1. is a Fehlerfreund Quickshell instance running?
               │    yes → qs ipc call … check     (re-check in the same instance)
               │    no  → qs -p <ui dir>  with mode=check
               ▼
         Quickshell UI (QML)   toast ─► floating window
               │ runs as a child process
               ▼
         fehlerfreund check --json
               │ reads selection, gate → mentor, writes SQLite
               ▼
         JSON Lines on stdout: a "read" event, then the result (contract below)

Super+Shift+G ──► fehlerfreund-ui last  → same UI, runs `fehlerfreund last --json`
```

### 1. Hotkeys (Hyprland)

Two binds in `~/.config/hypr/keybinds.lua`, following the existing `hl.bind` style:

- `SUPER + G` runs `fehlerfreund-ui check`
- `SUPER + SHIFT + G` runs `fehlerfreund-ui last`

Both are unused in the current config. The keys stay configurable through the bind itself; Fehlerfreund needs no key config of its own.

### 2. Reading the text

`fehlerfreund check` reads the text itself, as its first action:

1. `wl-paste --primary --no-newline`, the Wayland primary selection. Selecting text sets it in most applications (GTK, Qt, Firefox/Chromium, most Electron apps), so the user does not need to press Ctrl+C.
2. If the primary selection is empty, it falls back to `wl-paste --no-newline` (the clipboard) and reports `"source": "clipboard"`. That covers applications that do not set the primary selection: the user copies and then presses the hotkey.
3. If both are empty or only whitespace, it returns `status: "empty_selection"` without calling any model.

**Stale selections.** On Wayland the primary selection holds whatever was selected last, anywhere, even minutes ago, so it is rarely empty. Without countermeasures, a user who presses Ctrl+C in an app that does not set the primary selection would get an old, unrelated selection checked and sent to OpenRouter. Two measures guard against this:

- **Clear after reading.** Right after reading the primary selection, the command clears it (`wl-copy --primary --clear`). A selection is therefore used at most once, and only selections made since the last check can be picked up. The clipboard is never cleared, since it belongs to the user.
- **Preview and cancel.** Before any network call, the command reports the first words of the text and its source to the UI (the `read` event below). The "checking…" toast shows them with a ✕. The command then waits a short grace period (about 1 s, configurable) before calling the gate, so a cancel within that time sends nothing. Cancel kills the command; a later cancel still stops the mentor call if it has not started.

Text is read once per check and never kept anywhere but in the database (subject to `storage.store_text`). The command neither watches nor polls the selection.

### "Check anyway"

The "looks good" toast has a **Check anyway** button. The UI still holds `original` from the result, because the selection has been cleared, so it runs `fehlerfreund check --json --force --stdin` and writes that text to the command's stdin. With `--force`:

- the gate still runs and its score is recorded, because the gate false-pass KPI compares the gate's score with what the mentor finds;
- the mentor runs regardless of the score;
- the request is stored with `forced_mentor = 1` and `source` from the earlier check;
- the result has `"forced": true`, and the UI shows the normal "N mistakes" or "looks good" result.

### 3. The Quickshell UI

Lives in its own config folder (location: see "Left to the builder"), started with `qs -p <dir>`. The mode (`check` or `last`) is passed as an environment variable read with `Quickshell.env()`.

- **Lifecycle:** the instance starts on the hotkey, runs the command through a `Process`, shows the toast, and exits when the toast times out without being opened, or when the window is closed. Nothing stays resident.
- **Hotkey while open:** the launcher detects a running instance and sends it an IPC call (`IpcHandler`) to re-check. The UI then shows "checking…" again for the new selection rather than starting a second instance.
- **Toast:** a layer-shell `PanelWindow` on the overlay layer with **no keyboard focus**, placed top-center by default so it does not collide with DMS notifications. The position is a setting. Timeouts as in the product doc.
- **Floating window:** a layer-shell `PanelWindow` on the overlay layer, centered, taking keyboard focus on demand so Esc works. Links and search keywords open through `Qt.openUrlExternally` (`xdg-open`). "Copy corrected" runs `wl-copy`.
- **Rendering the diff:** the UI does not compute anything. It renders the `segments` array from the result: `same` as plain text, `del` red and struck through, `ins` green.
- **Waiting:** "checking…" with a spinner, the preview from the `read` event, its source, and a ✕ that kills the command. If the command has not answered within a timeout (default 60 s), the UI kills it and shows an error.

### 4. Colors

Background, surface, text and accent colors come from wallust, so the UI matches the current wallpaper theme. Add a wallust template (for example `colors-fehlerfreund.json`) to `~/.config/wallust/wallust.toml` that writes a small JSON palette, and have the UI read it at start. If the file is missing, the UI uses a built-in dark palette.

**Red and green are fixed and never taken from the palette**, so a mistake is always red and a correction always green, whatever the wallpaper.

### 5. The Python command

Commands used by the UI:

| Command | Purpose |
|---|---|
| `fehlerfreund check --json` | Read the selection (or clipboard), check it |
| `fehlerfreund check --json --force --stdin` | "Check anyway" on text given on stdin, mentor always runs |
| `fehlerfreund last --json` | Rebuild the result of the newest request |

Output is **JSON Lines** on stdout, one object per line, each with an `event` field:

1. `{"event": "read", "source": "primary", "preview": "ich habe gestern mit der Chef…", "chars": 74}`, sent by `check` as soon as the text is read and before any network call. It is omitted for `--stdin` and `last`, and when nothing was selected.
2. `{"event": "result", …}`: the result object below, always the last line.

Everything else goes to stderr or a log file. Exit code is 0 whenever a `result` line was printed, errors included, so the UI only has to handle the case where it gets no result at all.

How the command picks models, prompts the gate and mentor, and stores data is out of scope here. See [0002](../decisions/0002-use-openrouter-as-the-model-provider.md), [0003](../decisions/0003-put-a-cheap-gate-model-in-front-of-the-mentor.md) and [usage-and-cost-tracking](usage-and-cost-tracking.md). This document fixes only its interface to the UI.

`last` rebuilds the same object from the newest `requests` row. If text storage is off (`storage.store_text = false`), it returns an error saying the last result is not available.

## Result contract (schema version 1)

Annotated: the `//` comments are not part of the output.

```json
{
  "event": "result",
  "schema": 1,
  "status": "ok",                      // ok | empty_selection | error
  "forced": false,                     // true when run with --force
  "request_id": 123,                   // requests.id, null if nothing was stored
  "source": "primary",                 // primary | clipboard
  "outcome": "corrected",              // skipped (gate passed it) | corrected
  "original": "ich habe gestern mit der Chef gesprochen, weil das Projekt ist fertig.",
  "corrected": "ich habe gestern mit dem Chef gesprochen, weil das Projekt fertig ist.",
  "segments": [
    { "type": "same", "text": "ich habe gestern mit " },
    { "type": "del",  "text": "der", "mistake": 1 },
    { "type": "ins",  "text": "dem", "mistake": 1 },
    { "type": "same", "text": " Chef gesprochen, weil das Projekt " },
    { "type": "del",  "text": "ist fertig", "mistake": 2 },
    { "type": "ins",  "text": "fertig ist", "mistake": 2 },
    { "type": "same", "text": "." }
  ],
  "mistakes": [
    {
      "id": 1,
      "category": "case",
      "title": "mit + Dativ",
      "original": "mit der Chef",
      "correction": "mit dem Chef",
      "short": "„mit“ always takes the dative, so der Chef becomes dem Chef.",
      "lesson": "„mit“ belongs to the prepositions that always take the dative: aus, bei, mit, nach, seit, von, zu …",
      "examples": ["Ich fahre mit dem Bus.", "Sie spricht mit ihrer Mutter."],
      "links": [{ "title": "Präpositionen mit Dativ", "url": "https://…" }],
      "keywords": ["Dativpräpositionen", "mit + Dativ Übungen"]
    }
  ],
  "gate": { "score": 62, "threshold": 90, "model": "…" },
  "mentor": { "model": "…" },          // null when the gate skipped the mentor
  "cost_usd": 0.0031,
  "latency_ms": 4200,
  "error": null                        // or { "kind": "network|auth|model|timeout|internal", "message": "…" }
}
```

Rules:

- When `outcome` is `skipped`: `corrected` equals `original`, `segments` holds one `same` segment, and `mistakes` is empty.
- `segments` is a word-level diff of `original` against `corrected`, computed in Python. Concatenating the `same` and `del` texts gives `original`. Concatenating the `same` and `ins` texts gives `corrected`. The `mistake` field on a segment is optional: it links a change to a mistake block when the command can match them.
- `links` contains only URLs from the curated link list. The model never writes a URL. How the curated list is keyed and chosen from is decided with the mentor prompt (`prompts/`). `links` may be empty, and the UI then shows only the keywords. The stand-in command returns some mistakes with links and some without, so both cases get exercised.
- `error.message` is a sentence the UI can show as is.

## Effects on other documents

- **Mentor output schema (`prompts/`)** has to return, per mistake, `title`, `short`, `lesson`, `examples` and `keywords`, plus a choice from the curated link list.
- **Database ([usage-and-cost-tracking](usage-and-cost-tracking.md))** stores `category`, `original`, `correction` and `explanation` per mistake. It needs columns for the new fields, or one JSON column holding the full mistake object. Analysing model quality later also benefits from storing each model's raw response. Both belong to the pipeline design.
- **`requests.source`** takes `primary` or `clipboard` for Linux hotkey checks.
- **The pipeline** must support `--force` (gate runs and is recorded, mentor always runs, `forced_mentor = 1`), `--stdin`, and the grace period before the first network call.

## Left to the builder

- Where the UI folder and the launcher script live and how they are installed (for example the UI under `~/.config/quickshell/fehlerfreund/` so `qs -c fehlerfreund` also works, and the launcher on `PATH`).
- How the launcher detects a running instance (`qs -c/-p … ipc` failing, or `qs list`).
- Exact sizes, fonts, animation and the spinner.
- The wallust template's exact keys.
- The search URL used for keywords (default: a plain web search in the default browser).
