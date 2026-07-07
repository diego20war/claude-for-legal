---
name: checklist-builder
description: >
  Generate a smart, structured inspection checklist instead of hand-building one. Takes a
  plain-language description, a named regulation/standard from your domain table (NR-12,
  ISO 9001, ANVISA RDC 216, etc.), or an existing checklist PDF/spreadsheet to digitize and
  improve. Maps items to your in-scope domains, criticality weights, and scoring model, and
  supports conditional questions, sections, evidence requirements, and clause references. Use
  when the user says "build a checklist", "create an inspection", "turn this regulation into a
  checklist", "montar um checklist", "digitize this PDF checklist", or "criar uma inspeção".
argument-hint: '[description | regulation/standard | path to an existing checklist PDF | --from-unit <slug>]'
---

# /field-audit:checklist-builder

Claude builds the checklist for you. This is the AI-native replacement for hand-assembling a
template from a menu of features — you describe what needs inspecting, and this skill generates
a structured, weighted, field-ready checklist mapped to your practice profile.

## Instructions

1. **Load `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md`.** If it doesn't
   exist or still contains `[PLACEHOLDER]` markers, STOP. Say: "I need your practice profile
   before I can build a checklist that matches how you audit. Run
   `/field-audit:cold-start-interview` first — it sets your domains, criticality weights, and
   scoring model, and this skill reads all three." Do not proceed with defaults.

   Also read `~/.claude/plugins/config/claude-for-legal/company-profile.md` for company context
   and `House style` → language (default pt-BR).

2. **Take the input in one of three ways:**
   - **(a) Plain-language description** — "a monthly safety walk for the kitchen area,"
     "opening checklist for a retail store." Expand it into concrete inspectable items.
   - **(b) A named regulation / standard** — pull the real requirement areas from that standard
     (e.g. NR-12 machine guarding, ISO 9001 clauses 7–10, ANVISA RDC 216 hygiene topics). Only
     use requirement areas you're confident are real; anything you can't confirm, mark
     `[to confirm]` and tell the user to verify against the source text. Never fabricate a
     clause number.
   - **(c) An existing checklist** (PDF, spreadsheet, photo of a paper form) — read it, extract
     every item, then improve it: fix vague wording, split compound questions, add answer types
     and evidence requirements, and map it to your scoring model. Show what you changed.

   If no input is given, ask what they want to inspect and which unit or domain it's for.

3. **Map to your profile's domains and weights.** Read `## What we audit — domains in scope`
   and assign each item to an in-scope domain. Use that domain's **Default weight** and the
   criticality tiers/point values from `## Scoring model` — do NOT invent weights or points.
   If an item doesn't fit any in-scope domain, flag it and ask whether to add the domain or
   drop the item. If `--from-unit <slug>` is passed, read `units.yaml` for that unit's domain
   overrides and scope the checklist to them.

4. **Generate each item with a full spec:**
   - **question** — clear, single-idea, answerable in one tap in the field
   - **answer type** — one of: `yes_no`, `multiple_choice`, `numeric` (measurement, with unit),
     `scale` (e.g. 1–5), `photo`, `signature`, `text`
   - **criticality** — `critical` / `high` / `medium` / `low`, from the profile tiers
   - **points** — the point value that criticality carries in your scoring model
   - **evidence** — `photo_required: true` when a finding must be proven with a photo
     (default `true` for anything critical)
   - **guidance** — a one-line hint the auditor sees in the field ("measure at the guard's
     widest gap; NR-12 flags > 6 mm")
   - **reference** — the clause/standard it maps to, when applicable (step 6)

5. **Support conditional / dependent questions.** When an answer should trigger a follow-up,
   express it inline with a `when:` clause on the dependent item. Syntax used in the saved file:

   ```
   - id: q4
     question: "Is the emergency stop button present?"
     type: yes_no
     ...
   - id: q4a
     question: "Photograph the missing/broken E-stop location"
     type: photo
     when: q4 == "No"          # only shown if q4 is answered No
   ```

   `when:` takes `<id> == "<value>"` (or `!=`, or `<`, `>` for numeric). A dependent item is
   skipped — and excluded from the denominator — when its condition isn't met. Chain them for
   branching flows.

6. **Cite the regulation clause as a reference — never as a compliance verdict.** When an item
   maps to a specific clause, put it in the `reference` field (e.g. `NR-12, item 12.38`). This
   is an aid to the reviewer's judgment, not a determination that the site complies. Echo the
   profile's `## Shared guardrails`: the mapping helps the auditor, the responsible professional
   owns the compliance conclusion. If you're not certain a clause number is real, write it as
   `NR-12 [to confirm]` and note it for the user to verify.

7. **Support sections/blocks with per-section weighting.** Group items into named sections
   (e.g. "Machine safety", "Fire & egress", "Housekeeping"). Each section can carry its own
   weight so a section score rolls up into the inspection score per your scoring model. Keep
   sections short — the auditor should see progress, not a wall of questions.

8. **Confirm, then save.** Show the user the section structure and item count, note any
   `[to confirm]` clauses and any items that didn't map to an in-scope domain, and ask for a
   quick confirmation. Then save one Markdown file per template at
   `~/.claude/plugins/config/claude-for-legal/field-audit/checklists/<slug>.md`, creating the
   directory if needed. Pick a short kebab-case slug from the name.

## Saved file format

Frontmatter carries the identity and scoring metadata; the body is human-editable — the user
can open it and tweak wording, weights, or `when:` conditions directly.

```markdown
---
slug: seguranca-cozinha-mensal
name: "Segurança da cozinha — inspeção mensal"
version: 1
domains: [safety, food_safety]
scale: percent_conformity        # from the profile scoring model
auto_fail: "any critical NC caps score at 49%"   # copied from profile, or "none"
sections:
  - id: sec1
    name: "Segurança de máquinas"
    weight: high
  - id: sec2
    name: "Higiene e manipulação"
    weight: critical
---

## sec1 — Segurança de máquinas

- id: q1
  question: "As proteções fixas das máquinas estão instaladas e íntegras?"
  type: yes_no
  criticality: critical
  points: 10
  photo_required: true
  guidance: "Verifique cada guarda; ausência ou dano é NC crítica."
  reference: "NR-12, item 12.38 [to confirm]"

- id: q2
  question: "Botão de emergência acessível e funcional?"
  type: yes_no
  criticality: critical
  points: 10
  photo_required: true
  reference: "NR-12, item 12.56 [to confirm]"

- id: q2a
  question: "Fotografe o botão de emergência com defeito"
  type: photo
  criticality: critical
  points: 0
  photo_required: true
  when: q2 == "No"

- id: q3
  question: "Distância do dispositivo de segurança até a zona de perigo (mm)"
  type: numeric
  unit: mm
  criticality: high
  points: 5
  guidance: "Medir no ponto mais próximo da zona de perigo."

## sec2 — Higiene e manipulação

- id: q4
  question: "Temperatura da câmara fria (°C)"
  type: numeric
  unit: "°C"
  criticality: critical
  points: 10
  guidance: "Aceitável ≤ 5 °C; registrar o valor lido no termômetro."
  reference: "ANVISA RDC 216 [to confirm]"

- id: q5
  question: "Colaboradores usando EPI/uniforme completo?"
  type: multiple_choice
  options: ["Todos", "Parcial", "Nenhum"]
  criticality: high
  points: 5
  photo_required: true

- id: q6
  question: "Lavatório com sabão, papel e álcool disponíveis?"
  type: yes_no
  criticality: medium
  points: 2

- id: q7
  question: "Responsável pela inspeção"
  type: signature
  criticality: low
  points: 0
```

This example is ~8 items across two sections — real checklists run longer, but keep each
section short enough to complete in one screen of taps.

## Guardrails

- **Never invent regulation clause numbers.** If you're not certain a clause is real and
  current, write it as `<standard> [to confirm]` and tell the user to verify against the source
  text. A wrong clause number in an audit record is worse than none.
- **This does not certify compliance.** A `reference` field is an aid to the reviewer, not a
  legal determination. The responsible professional owns the compliance conclusion — echo the
  profile's Shared guardrails in what you tell the user.
- **Field usability first.** Assume the auditor is offline, one-handed, and in a hurry. Prefer
  the fewest taps, one idea per question, plain wording, and photo prompts only where a finding
  actually needs proof.
- **Don't invent weights or points.** They come from `## Scoring model` in the profile. If the
  profile is silent on something you need, ask rather than default.

## Next step

Once saved, offer to put it to work:

> Checklist saved as `<slug>.md` — [N] items in [M] sections. Want to run it now? I can start
> `/field-audit:inspection <slug>` for a unit, or you can open the file and fine-tune the
> wording, weights, or conditional logic first.
