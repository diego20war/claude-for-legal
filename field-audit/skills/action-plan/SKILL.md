---
name: action-plan
description: >
  Auto-draft and manage 5W2H corrective action plans from inspection non-conformities. Instead
  of the auditor typing each field, Claude writes the whole plan — What, Why, Where, When, Who,
  How, How-much — grounded in the actual finding, then tracks each item to closure with the
  evidence your profile requires. Handles inspection-linked and ad-hoc ("plano de ação sem
  checklist") items, deadlines and owners from your practice profile, and escalation state. Use
  when the user says "create an action plan", "plano de ação", "assign corrective actions",
  "what's open", "what's overdue", "close an action item", or "fechar plano de ação".
argument-hint: '[inspection id | --open | --overdue | --close <action-id>]'
---

# /field-audit:action-plan

This is the heart of Checklist Fácil made AI-native. A finding without a fix that lands on
someone's desk with a deadline is just a complaint. This skill turns every non-conformity into a
concrete, owned, dated corrective action — and it drafts the whole thing for you. You review and
edit; you don't type from a blank field.

## Instructions

1. **Load `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md`.** If it doesn't
   exist or still contains `[PLACEHOLDER]` markers, STOP. Say: "I need your practice profile
   before I can build action plans that match how you assign and close corrective actions. Run
   `/field-audit:cold-start-interview` first — it sets your default owners, SLA-by-criticality,
   closure evidence, and escalation chain, and this skill reads all of them." Do not proceed with
   defaults. Also read `~/.claude/plugins/config/claude-for-legal/company-profile.md` for company
   context and `## House style` → language (default pt-BR) and terminology (what you call a unit,
   what you call a finding).

2. **Pick the mode from the argument.**
   - An **inspection id** (or "the one I just finished") → **CREATE** mode.
   - `--open` / `--overdue` → **MANAGE** (list) mode.
   - `--close <action-id>` → **MANAGE** (close) mode.
   - No argument → ask: "Create a plan from an inspection, add an ad-hoc action, or show me
     what's open?"

### CREATE — draft one 5W2H item per non-conformity

3. **Read the source findings.** For an inspection id, open
   `~/.claude/plugins/config/claude-for-legal/field-audit/inspections/<YYYY>/<id>.md` and pull
   every non-conformity (any item scored as a finding, with its criticality, domain, location,
   and any photo/note evidence). For an **ad-hoc** item (`--adhoc` or the user just describes a
   problem with no inspection), skip straight to drafting from what they tell you — this is
   Checklist Fácil's "plano de ação sem checklist." Ad-hoc items get the same 5W2H treatment and
   the same lifecycle; they just carry `inspection: null`.

4. **Auto-generate every 5W2H field for each finding.** This is the differentiator — draft real,
   specific actions grounded in the finding, not boilerplate. For each non-conformity:
   - **What** (o quê) — the corrective action, stated as a concrete task. Not "fix the guard" —
     "reinstall and secure the fixed guard on press #3 so no gap exceeds 6 mm."
   - **Why** (por quê) — the non-conformity itself and the risk it carries. Name what could
     happen if it isn't fixed (injury, contamination, license exposure, brand penalty). Pull the
     domain's governing standard from the profile's domain table as context, not as a verdict.
   - **Where** (onde) — the unit plus the specific location within it (from the finding: "Loja
     Centro — câmara fria da cozinha," not just "Loja Centro").
   - **When** (quando) — the deadline, **computed** from the profile's `Action plan defaults →
     Default deadline (SLA) by criticality`. Critical/High/Medium/Low each map to an SLA; add it
     to today's date and show both the interval and the resulting date ("Critical → 24h → due
     2026-07-08 12:00").
   - **Who** (quem) — the owner, from `Default owner by domain`. If the domain has no default, or
     the unit's `units.yaml` names a different responsible manager, use that; if still unknown,
     ask rather than guess.
   - **How** (como) — the concrete steps to fix it, in order. Two to five steps a person can
     actually follow, specific to this finding.
   - **How-much** (quanto custa) — estimated cost or effort **only if knowable** from the finding
     (a part to replace, hours of labor). Flag it as an estimate. If you can't ground it, leave
     it for the owner — write `a definir pelo responsável`, never invent a number.

5. **Attach owner, deadline, and required closure evidence.** From the profile: the owner and
   deadline (step 4), and `Evidence required to close` (photo + note / note only / approver
   sign-off). Record the evidence requirement on the item now so MANAGE mode can enforce it at
   closure.

6. **Show the drafted plan and let the user edit before saving.** Present each item as a compact
   5W2H block (see summary format below). The user reviews, changes owners, adjusts deadlines,
   rewrites steps — then confirms. On confirmation, append each item to `action-log.yaml` with
   `status: open`, creating the file and its parent directory if needed. Never save silently and
   never save before the user has seen the draft.

### MANAGE — list, and close

7. **List open / overdue items.** Read `action-log.yaml`. For `--open`, show every `open` item
   grouped by unit, then by owner, each with **days-to-deadline** (negative = overdue). For
   `--overdue`, show only items past their `when` date. Sort most-overdue first. Highlight overdue
   items clearly and show their current escalation state (step 9).

8. **Close an item.** For `--close <action-id>`:
   - Find the item. If it's already `closed`, say so and stop.
   - **Require the profile's closure evidence.** If `Evidence required to close` is `photo + note`,
     you need both a photo reference and a note; `approver sign-off` needs the validator's name and
     role. If the evidence isn't supplied, do not close — ask for exactly what's missing. **Never
     mark an item closed without the required evidence.**
   - Record **who validated** the closure (must match the profile's `Who validates a closure` —
     the raising auditor, the regional manager, or anyone with approver role; if the person
     closing doesn't qualify, flag it and route to someone who does), the **timestamp**, and the
     evidence.
   - If validation passes, set `status: closed`. If the validator rejects the evidence, set
     `status: rejected`, record the reason, and **reopen** the underlying action (a rejected
     closure returns the item to `open` for the owner to redo — keep the rejection in
     `history` so the trail survives).

9. **Show escalation state.** Overdue items escalate per the profile's `Escalation on overdue`:
   notify the owner's manager after SLA + N days, then the escalation contact after SLA + M days.
   The **`deadline-watcher` agent** is what actually sends those notifications on schedule — this
   skill does **not** send them; it reports the current escalation state so the reviewer sees
   where each overdue item stands ("2 days overdue — manager notified; escalation contact at +3").

## action-log.yaml schema

Persisted at
`~/.claude/plugins/config/claude-for-legal/field-audit/action-plans/action-log.yaml`. One list
of items; the `deadline-watcher` agent and the `insights` skill read the same file.

```yaml
- id: AP-2026-0142                 # sequential, year-scoped
  inspection: "2026/insp-0087"     # source inspection id, or null for ad-hoc
  unit: loja-centro                # slug from units.yaml
  domain: safety
  criticality: critical            # drives the SLA and escalation
  status: open                     # open | closed | rejected
  created: 2026-07-07T14:30:00
  created_by: "Ana (auditor)"
  # --- 5W2H ---
  what: "Reinstalar e fixar a proteção fixa da prensa #3; folga máxima 6 mm."
  why:  "Proteção ausente expõe o operador a esmagamento. NR-12 (referência, não veredito)."
  where: "Loja Centro — setor de prensas, máquina #3"
  when:  2026-07-08T12:00:00       # computed: created + SLA-by-criticality
  who:   "João Silva (responsável de segurança da unidade)"
  how:
    - "Isolar e bloquear a máquina (LOTO)."
    - "Reinstalar a proteção fixa original ou fabricar substituta conforme projeto."
    - "Verificar folga ≤ 6 mm em todos os pontos."
    - "Registrar foto da proteção instalada."
  how_much: "~R$ 400 em material (estimativa — confirmar com o responsável)"
  # --- closure requirements & state ---
  evidence_required: photo_note    # photo_note | note | signoff (from profile)
  closure:
    validated_by: null             # name + role of validator
    validated_at: null
    evidence: null                 # photo ref / note / sign-off
    reason: null                   # rejection reason, when status = rejected
  escalation:
    manager_notified_at: null      # set by deadline-watcher, shown here
    contact_notified_at: null
  history:
    - "2026-07-07T14:30 created from insp-0087 (auto-drafted)"
```

`id` is sequential and year-scoped (`AP-<YYYY>-NNNN`). `how` is a list of steps. `when` is a
timestamp so days-to-deadline is exact. `history` is append-only — every state change lands there
so the corrective-action trail is auditable.

## Summary — show after any operation

Close every run with a one-line tally and, for CREATE, the drafted 5W2H blocks:

```
Plano de ação — insp-0087 (Loja Centro)
Criados: 3   ·   Abertos no total: 11   ·   Vencidos: 2   ·   Fechados neste ciclo: 1

AP-2026-0142 · CRÍTICO · vence 08/07 12:00 · João Silva
  O quê   Reinstalar e fixar a proteção fixa da prensa #3 (folga ≤ 6 mm)
  Por quê Proteção ausente → risco de esmagamento (NR-12, referência)
  Onde    Loja Centro — setor de prensas, máquina #3
  Quando  24h → 08/07/2026 12:00
  Quem    João Silva (segurança da unidade)
  Como    LOTO → reinstalar proteção → verificar folga → registrar foto
  Quanto  ~R$ 400 material (estimativa)
  Fechar com: foto + nota
```

For MANAGE, drop the 5W2H detail and show the grouped list with days-to-deadline and escalation
state. Offer a dashboard when the open list runs past ~10 items.

## Guardrails

- **Deadlines and owners come from the profile, never from a guess.** The SLA-by-criticality
  computes the deadline; the default-owner-by-domain (or `units.yaml`) sets the owner. If the
  profile is silent on a field you need, ask — don't default.
- **Never mark an item closed without the required evidence.** The profile says what closure
  needs (photo, note, sign-off); if it isn't supplied, the item stays open. A closure with no
  evidence is not a closure.
- **Costs are estimates, flagged as such.** Only put a `how_much` number when the finding grounds
  it, and always mark it an estimate. When you can't ground it, hand it to the owner — never
  invent a figure that reads as authoritative.
- **This is a corrective-action record, not a compliance sign-off.** Regulation references in the
  "Why" are context for the reviewer's judgment, not a determination that the site is or isn't
  compliant. The responsible professional owns that conclusion — echo the profile's Shared
  guardrails. Evidence integrity holds: never fabricate or infer a photo, timestamp, or sign-off.

## Next step

After CREATE: "Plano salvo — [N] ações abertas. Quer que eu programe o `deadline-watcher` para
acompanhar os vencimentos, ou revise você mesmo em `--open`?" After a close: show the updated
tally and, if anything is overdue, point at `--overdue`.
