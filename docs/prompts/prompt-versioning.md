---
title: Prompt versioning
summary: How gate and mentor prompts are stored, tuned in a draft, released as frozen numbered versions, fingerprinted, compared and traced in the database.
status: draft
updated: 2026-12-10
---

# Prompt versioning

Why it works this way: [0010](../decisions/0010-version-prompts-as-frozen-folders-with-a-draft.md). How the pipeline uses prompts: [check-pipeline](../system-design/check-pipeline.md#prompts).

## Layout

The prompts live in the repository at `prompts/` (top level, next to the code; this `docs/prompts/` folder documents them).

```
prompts/
├── gate/
│   ├── draft/
│   │   ├── system.md
│   │   ├── user.md          # contains {{message}}
│   │   └── settings.toml    # every request parameter except the model id
│   ├── v1/
│   └── v2/
├── mentor/
│   ├── draft/
│   ├── v1/
│   └── …
└── versions.lock            # fingerprint of every released version
```

`versions.lock` is plain TOML, one entry per released version:

```toml
[mentor.v1]
fingerprint = "9c41e0…"   # full SHA-256
released    = "2026-12-14"
note        = "first working version"
```

## Fingerprint

The SHA-256 over the three files of a version, each file name and content in a fixed order. It is stored in full (database, `versions.lock`) and shown as its first 6 hex characters. It identifies exactly what was sent, apart from the message and the model id.

`settings.toml` holds temperature, max tokens, reasoning settings, provider routing preferences and the structured-output mode (`json_schema`, `json_object`, `none`), so all of them are part of the version.

## Workflow

1. **Tune the draft.** Edit `prompts/<role>/draft/` and set `prompt = "draft"` for that role in `config.toml`. Every check is recorded as `draft` with the draft's current fingerprint, and the database keeps the full text of every fingerprint, so each tweak stays traceable even if it is never released.
2. **Compare.** `fehlerfreund compare --prompts v3,draft` runs the same message through the last release and the draft, side by side. `--models a,b` compares models instead, or both at once.
3. **Release.** `fehlerfreund prompts release mentor --note "kürzere Lektionen"` copies `draft/` to the next number (`v4/`), records its fingerprint and note in `versions.lock`, and prints the new label. Set `prompt = "v4"` in the config to use it. Commit `prompts/` with the change.
4. **Released versions are frozen.** If the files of `v4/` ever stop matching the fingerprint in `versions.lock`, the command refuses to use `v4` and says so. To change it, edit the draft and release `v5`.

Other commands:

- `fehlerfreund prompts list`: every version per role, its fingerprint, release date, note, and how many checks used it.
- `fehlerfreund prompts diff v3 v4` (or `v4 draft`): a unified diff of the three files.

## Tracing a result back

Each model call stores the version label and the fingerprint. The `prompts` table maps the fingerprint to the full text. A result from three months ago can therefore be traced to the exact system prompt, user prompt and settings, whether it came from a release or from a draft that was overwritten long ago.

## Rules for writing prompts

- The system prompt holds everything that does not change per message: role, rules, rubric, categories, output format. Nothing per-message goes there, so providers can cache it.
- The user prompt holds `{{message}}` exactly once.
- Lessons, titles, examples and search terms are requested in German ([0011](../decisions/0011-write-lessons-in-german.md)).
- Categories are the fixed English keys listed in [check-pipeline](../system-design/check-pipeline.md#mentor-output).
- No URLs ([0012](../decisions/0012-show-search-terms-instead-of-curated-links.md)).
