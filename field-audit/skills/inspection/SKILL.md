---
name: inspection
description: >
  Run a saved checklist against a unit as a live field inspection, capturing answers,
  photos, measurements, and proof-of-visit evidence, then scoring the result per your
  profile's scoring model. Use when the user says "run an inspection", "start a
  checklist", "inspect <unit>", "aplicar checklist", or "fazer inspeção". Produces a
  scored inspection record and hands non-conformities off to review and action plans.
argument-hint: '[checklist slug] [--unit <slug>]'
---

# /inspection

Runs a field inspection: walks a saved checklist item by item, captures answers and
evidence, computes a score against your profile's scoring model, and saves a scored
record. This is the conversational equivalent of executing a checklist in a field app —
one item at a time, minimal friction, offline-friendly.

## Instructions

1. **Load `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md`.** If it's
   missing or any `[PLACEHOLDER]` marker remains, STOP and say: "This plugin needs setup
   before it can run an inspection. Run `/field-audit:cold-start-interview` first — the
   checklists, scoring, and terminology all come from it." Do not run against defaults.
   Also read `~/.claude/plugins/config/claude-for-legal/company-profile.md` for company
   context. Use the profile's House style language and terminology throughout — if they
   say "loja" and "não conformidade," you say that too.

2. **Resolve the checklist and the unit.**
   - Checklist: from the slug argument, else list what's in `checklists/` and ask which.
     Load `checklists/<slug>.md` — the template, its items, weights, criticality tiers,
     and any conditional/dependent branches.
   - Unit: from `--unit <slug>`, else read `units.yaml` and ask which unit. Load that
     unit's row and apply its `domains` overrides — skip checklist items whose domain the
     unit doesn't carry. If the checklist references a domain the unit inherits, keep it.
   - Confirm both back in one line before starting: "Running **[checklist name]** at
     **[unit name]** ([region]). Ready when you are."

3. **Capture inspection metadata up front — including proof of visit.**
   - **Auditor:** ask, or default to the user (`diego@rdk.eco.br` → their name if known).
   - **Date/time:** ask for the visit date; record start timestamp if the auditor gives
     one. Do NOT invent a timestamp.
   - **Geolocation:** if the auditor provides coordinates (or a device shares them),
     record them. If not provided, record `geolocation: not captured` and tell the user
     plainly: "No coordinates captured — this weakens the proof-of-visit on this record."
     NEVER fabricate or infer coordinates from the unit's known address.
   - This models a field app's geolocation + timestamped-photo *prova de execução*. The
     strength of the record depends on this evidence being real, so treat it as such.

4. **Walk the checklist, one item at a time.** Keep it fast — present a single item, take
   the answer, move on. For each item accept:
   - an **answer** (conforme / não conforme / N/A, or the item's own response type —
     yes/no, a rating, a selection, a measured value);
   - **evidence** — a photo file path or a described observation ("cracked tile at the
     prep station, photo `IMG_204.jpg`"). Record the reference exactly as given;
   - a **measurement** where the item calls for one (temperature, count, dimension);
   - a **note** for context.

   Respect conditional logic: when an answer closes a branch (e.g. "no walk-in cooler on
   site"), skip its dependent items and mark them `skipped — not applicable` rather than
   asking them. Never ask a question the branch logic has ruled out.

5. **Support OFFLINE MODE.** Assume the auditor may be offline, one-handed, and in a
   hurry. Never block an item on a lookup, a photo upload, or an integration call —
   collect the whole checklist first, defer enrichment to sync time. If the user wants to
   stop partway, save what's captured as a partial inspection (status `in-progress`) to
   `inspections/<YYYY>/<id>.md`, and tell them how to resume: "Saved as `[id]`. Run
   `/field-audit:inspection [checklist] --unit [unit]` and I'll pick up where we left
   off." On resume, load the partial record and continue from the first unanswered item.
   Photo/geo enrichment (attaching files, reverse-geocoding, posting to storage) happens
   at sync, not mid-walk.

6. **Score using the profile's Scoring model.** Apply exactly what `## Scoring model`
   says — don't improvise a scale:
   - **Weighting:** equal or weighted by criticality, using the profile's point values
     (Critical / High / Medium / Low).
   - **N/A handling:** excluded from the denominator (default) or counted as conformant,
     per the profile — this changes the math, so follow it.
   - **Auto-fail:** if the profile sets one (e.g. "any Critical non-conformity caps the
     score at 49%"), apply it and say which item triggered it.
   - **Passing threshold:** compare the final score to the profile's threshold (pass /
     conditional / fail) and label the result.
   - Show a **running score** as you go if the user wants it, and the **final score** with
     the arithmetic visible ("47 of 55 weighted points = 85% → pass"). Missing evidence
     does not raise a score — an unverified item is not a conformant item (see Guardrails).

7. **For every failed / non-conformant item, hand off to `nonconformity-review`.** Pass it
   the item, the answer, the criticality tier, and any photo/evidence reference. That skill
   classifies severity (canonical scale, rounding up when ambiguous) and analyzes photo
   evidence where present. Carry its severity back into the record as a **floor** — the
   inspection record never silently downgrades a severity the review assigned. Note that
   these non-conformities will flow into an action plan.

8. **Save the inspection record** to
   `~/.claude/plugins/config/claude-for-legal/field-audit/inspections/<YYYY>/<id>.md`.
   Use an id like `<unit-slug>-<checklist-slug>-<YYYY-MM-DD>` (append `-2` etc. on
   collision). Frontmatter, then body:

   ```yaml
   ---
   id: loja-centro-seguranca-2026-07-07
   checklist: seguranca-nr
   unit: loja-centro
   auditor: "[name]"
   datetime: "2026-07-07T09:14:00-03:00"   # or "date only" if no time given
   geolocation: "-23.5505,-46.6333"        # or "not captured"
   score: 85
   result: pass                             # pass | conditional | fail
   status: complete                         # complete | in-progress
   ---
   ```

   Body: per-item results (item, answer, criticality, evidence ref, note, skipped flag),
   then a **Non-conformities** list with each NC's severity from step 7. Don't narrate the
   save — do it, then show the summary.

9. **Show a crisp summary.** Score and pass/fail up top, then the top non-conformities
   (severity-ordered), then coverage: items answered, skipped, and any recorded as
   unverified for missing evidence. If proof-of-visit is weak (no geo, no timestamps, no
   photos on failed items), say so in one line — a reviewer needs to know how well this
   visit is evidenced.

10. **Offer action plans.** Close with: "Want me to open action plans for these
    non-conformities? Run `/field-audit:action-plan [id]` and I'll draft a 5W2H item for
    each, with owners and SLAs from your profile." Offer a dashboard view if the
    non-conformity list is long (severity, owner, deadline columns).

## Guardrails

- **Evidence integrity.** Never invent, alter, or infer photos, geolocation, or
  timestamps. Record only what the auditor actually provides. Where an item has no
  supporting evidence, it is **unverified** — not conformant. Unverified items do not earn
  points and are called out in the summary.
- **This is a record, not a certification.** The inspection produces findings and a score
  for a responsible reviewer to sign off on. It does not certify that a unit is compliant
  with any NR, ISO clause, or sanitary code — the mapping from a checklist item to a
  regulation is an aid to judgment, not a legal determination. The responsible
  professional owns the compliance conclusion.
- **Respect house-style.** Use the profile's language and terminology for every prompt,
  label, and the saved record. The auditor should recognize their own words, not the
  plugin's defaults.
- **Field reality over completeness.** Fewest taps, one item at a time, never block on a
  slow lookup. A partially-captured inspection saved and resumable beats a perfect one the
  auditor abandoned in the field.
