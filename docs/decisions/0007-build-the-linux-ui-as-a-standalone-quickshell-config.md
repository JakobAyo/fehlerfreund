---
title: Build the Linux UI as a standalone Quickshell config
summary: The toast and window are a standalone, on-demand Quickshell config calling the Python command, not a DMS plugin, to avoid depending on DMS.
status: active
updated: 2026-12-10
---

# Build the Linux UI as a standalone Quickshell config

## Context

On Linux the result is shown as a toast, then as a floating window with colored corrections, links and longer explanations (see [check-and-correction-view](../product/check-and-correction-view.md)). `notify-send` cannot show that: it is plain text with little room. The user runs Hyprland with DankMaterialShell, which is built on Quickshell and supports plugins, and has written DMS plugins before.

## Decision

The UI is its own Quickshell config, started on demand with `qs -p` when the hotkey is pressed and exited when the user is done. It shows the toast and the floating window as layer-shell surfaces and gets its result from the Python command `fehlerfreund check --json`. All logic stays in that command. The UI only displays the JSON. Colors come from a wallust-generated palette, except red and green, which are fixed.

Details: [linux-desktop-integration](../system-design/linux-desktop-integration.md).

## Alternatives considered

- DMS plugin: rejected. It ties Fehlerfreund to DMS and its plugin API; the user does not want that dependency.
- `notify-send` only: rejected. Plain text, limited length, no colors, no room for lessons.
- PySide6 window from Python: rejected. It does not match the desktop and needs Hyprland window rules, though it would have run on Windows unchanged.
- Local web page in a browser window: rejected. Slow to open and heavy for a quick check.

## Consequences

- Fehlerfreund keeps working if the user changes or drops DMS, as long as Quickshell is installed.
- No resident process: startup cost is paid on each hotkey press, which is small compared with the model calls.
- The Windows version needs a different UI, but reuses the command and its JSON contract unchanged.
- The UI must load its own theme colors, since it does not get DMS's.
