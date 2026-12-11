---
title: Check flow and correction view
summary: What the user does and sees: select text, press a hotkey, get a toast, open a floating window with red/green corrections and a mini-lesson per mistake.
status: draft
updated: 2026-12-10
---

# Check flow and correction view

How it is built on Linux: [linux-desktop-integration](../system-design/linux-desktop-integration.md). Why only on a hotkey: [decision 0006](../decisions/0006-check-text-only-on-an-explicit-hotkey.md).

## Why

The user writes German in everyday tools (email, chat, browser forms) and wants to learn from their own mistakes at the moment they make them, without a tool that watches their typing. A check happens only when they ask for it.

## The flow

1. The user selects the whole text they wrote, in any application.
2. They press **Super+G**.
3. A small **toast** appears and shows "checking…" with the first few words of the text it is about to check and a **✕** to cancel. That way, an old selection picked up by mistake is visible and can be stopped (see the system design).
4. The toast changes to the result:
   - **looks good ✓** (green): the gate rated the text at or above the threshold. A **Check anyway** button runs the full review regardless. Such forced checks are recorded as such, which is how the gate's wrong "looks good" verdicts get measured.
   - **N mistakes** (red): a one-line preview of the first correction, plus two buttons, **Open lesson** and **Copy corrected**.
   - **Nothing selected**, or an **error** (no network, missing API key, model failure), stated in plain words.
5. **Open lesson** (or a click on the toast) opens the **floating window**.
6. **Super+Shift+G** reopens the last result, for when the toast vanished before the user looked.

Fehlerfreund never types into or changes the user's window. The user pastes the corrected text themselves.

## The toast

```
┌ Fehlerfreund ───────────── 2 mistakes ┐
│ mit ~~der~~ dem Chef · weil … fertig ist │
│ [📖 Open lesson]  [⧉ Copy corrected]   │
└────────────────────────────────────────┘
```

- It does not take keyboard focus, so the user can keep typing while it shows.
- It disappears by itself: "looks good" after about 4 seconds, "N mistakes" after about 10 seconds. It stays while the pointer hovers over it. Errors stay until clicked away.
- When the text came from the clipboard instead of the selection (see the system design), the toast says so.

## The floating window

```
┌ Fehlerfreund ─────────────────────────────────────────────┐
│ ich habe gestern mit ~~der~~ dem Chef gesprochen, weil das │
│ Projekt ~~ist fertig~~ fertig ist. …      [⧉ Copy corrected]│
│                                                            │
│ ① mit + Dativ                                Kasus     ▾   │
│   Nach „mit“ steht immer der Dativ …  (short rule)         │
│   Ausführlichere Erklärung des Musters …                   │
│   Mehr Beispiele           │ Nachschlagen                  │
│   Ich fahre mit dem Bus.   │ [Dativpräpositionen]          │
│   Sie spricht mit ihrer …  │ [mit + Dativ Übungen]         │
│                                                            │
│ ② Verb am Ende nach „weil“               Verbposition  ▸    │
│                                                            │
│ gate 62 % · gate v2 · mentor draft·3f2a1c · 0.31 ¢ · 4.2 s │
└────────────────────────────────────────────────────────────┘
```

- **The corrected text, shown as a diff of the user's own text:** removed or wrong words are red and struck through, and inserted or corrected words are green.
- **Copy corrected** puts the full corrected text on the clipboard.
- **One block per mistake:** a short title, a category, a short rule, and a "mini-lesson" with a deeper explanation, two or three example sentences and search keywords, all in German ([0011](../decisions/0011-write-lessons-in-german.md)). The first mistake is expanded and the rest are collapsed.
- **No links** ([0012](../decisions/0012-show-search-terms-instead-of-curated-links.md)). The search keywords tell the user what to look up.
- **Search keywords** are German grammar terms the user can look up. Clicking one opens a web search for it in the default browser.
- **A small footer** shows the gate score, the prompt version and model behind the result, the cost and the time taken. A draft prompt shows its fingerprint too (`draft·3f2a1c`), so while tuning prompts the user knows which version they are judging.
- **Esc** closes the window. So does the close button.

## Non-goals

- No history, review or statistics screens. The local database exists for later analysis of cost and model quality with SQL, not for the user to browse in the UI.
- No automatic replacement of the user's text.
- No checking while typing.
