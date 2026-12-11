---
title: Check text only on an explicit hotkey
summary: Fehlerfreund reads text only when the user selects it and presses a hotkey; it never captures keystrokes, watches typing or writes into other windows.
status: active
updated: 2026-12-10
---

# Check text only on an explicit hotkey

## Context

Fehlerfreund needs the German text the user is writing, in whatever application they write it in. There are several ways to get it: watch keystrokes, watch the clipboard, integrate with each application, or let the user hand the text over. The user does not want anything recording their keystrokes. The text may include private emails, and it leaves the machine on every check (see [0002](0002-use-openrouter-as-the-model-provider.md)).

## Decision

The user selects the text and presses a hotkey (Super+G on Linux). Only then does Fehlerfreund read the text, from the Wayland primary selection, with the clipboard as a fallback. Results are shown to the user. Fehlerfreund never types into or modifies the other application; the user copies the corrected text and pastes it themselves.

Details: [linux-desktop-integration](../system-design/linux-desktop-integration.md).

## Alternatives considered

- Keystroke capture or a global input listener: rejected. It records everything typed, including passwords, and is exactly what the user does not want.
- Watching the clipboard: rejected. It sends text the user did not intend to check, and it runs all the time.
- Plugins per application (Thunderbird, browser): rejected for now. Each app needs its own integration, and the hotkey works everywhere.
- Replacing the selected text automatically (`wtype`/`ydotool`): rejected. It can type into the wrong window, and the user should see every change before it goes in.

## Consequences

- Works in any application that supports selecting text. Applications that do not set the primary selection need a Ctrl+C before the hotkey.
- Nothing runs between checks, so there is no background privacy risk and no idle cost.
- The user has to select the whole text. Partial selections are checked as they are.
- The primary selection keeps old text, so a stale selection could be sent by mistake. Fehlerfreund clears the primary selection after reading it and shows a preview with a cancel button and a short grace period before any network call.
