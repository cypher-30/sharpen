---
name: explore
description: Use at the start of a redesign or open-ended change when you don't know exactly what you want yet — only that something feels off. Forces an audit-and-propose-options pass (critique of current state + 2-4 concrete directions) before any code/design changes are made, so you react to concrete options instead of guessing from adjectives.
user-invocable: true
---

# /explore — Audit & Propose Directions (no building yet)

Arguments passed: $ARGUMENTS (what feels off, if known — can be as vague as "I don't like the UI")

Do NOT modify any files in this pass. This is diagnosis + options only, not execution.

1. **Inventory the current state** relevant to $ARGUMENTS. Read the actual screens/files/components involved — don't guess from memory. Note the current patterns: colors, typography, spacing, layout, navigation structure, information density, component styles, whatever's relevant to the domain.

2. **Write a short, honest critique.** What specifically feels dated/cluttered/inconsistent/off — tied to concrete examples (screen names, specific components, specific files/lines), not generic adjectives like "not modern enough." If something is actually fine, say so — don't manufacture criticism to fill space.

3. **Propose 2-4 distinct directions.** For each one give:
   - A short name/vibe descriptor
   - What would concretely change (colors, layout, component patterns, hierarchy — concrete enough to picture, not "make it feel premium")
   - A reference point if one helps (a comparable app/product this direction resembles, or an existing screen in the same app worth modeling the rest after)
   - Rough effort/risk (cosmetic tweak vs. structural rework)

   If the user has given reference screenshots or named apps they like, ground the directions in those instead of inventing from scratch.

4. **Do not pick one.** End by asking which direction — or which mix of elements from different directions — the user wants to pursue. That answer is the input to a `/bigtask` brief for the actual redesign; this pass produces no diffs.
