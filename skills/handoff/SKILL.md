---
name: handoff
description: Use before /clear-ing a session on a task that isn't finished, or proactively at natural checkpoints in multi-hour work (end of a phase, before stepping away from the laptop). Writes a HANDOFF.md capturing exactly what's needed to resume cold in a new session, without carrying forward the full conversation.
user-invocable: true
---

# /handoff — Session Handoff Note

Arguments passed: $ARGUMENTS (optional — specific focus for the handoff, e.g. "chapters 1-3 tense fixes")

Write `HANDOFF.md` in the current project root (or update it if it already
exists — keep it to one file per project, overwrite stale sections rather
than appending forever). Include:

1. **What was asked** — the original request in one or two sentences
2. **What's done** — concretely, with file paths, not vague ("fixed X in Y.kt")
3. **What's NOT done / next step** — the specific next action, not "continue the work"
4. **Decisions locked in** — anything the user explicitly chose that shouldn't
   be re-litigated (naming, library choices, design directions they rejected)
5. **Known landmines** — anything that broke before, anything fragile,
   any environment quirk (ports, paths, credentials location — never the
   credential value itself)
6. **One-line resume prompt** — the exact message the user should paste into
   the next fresh session to pick this up with zero ambiguity

Keep the whole file under ~40 lines. It's a resume anchor, not documentation.
