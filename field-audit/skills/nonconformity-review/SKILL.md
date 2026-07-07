---
name: nonconformity-review
description: >
  Internal: classifies and analyzes the non-conformities found during an inspection —
  confirms effective severity against the profile's criticality weights, reads any photo
  evidence to corroborate the finding and surface hazards the checklist missed, checks
  recurrence against prior inspections, and hands a structured findings list to the
  action-plan skill. Loaded by /field-audit:inspection, not run on its own.
user-invocable: false
---

# Non-Conformity Review

## Setup and profile

**Read the config first.** This skill reads `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md` — never the template that ships with the plugin. If that file is missing or still holds `[PLACEHOLDER]` markers, stop and tell the user to run `/field-audit:cold-start-interview`. Also read `~/.claude/plugins/config/claude-for-legal/company-profile.md` for shared company facts.

You are handed the in-progress inspection record by `/field-audit:inspection`: the unit, the checklist used, and the list of items marked non-conformant with whatever evidence (photos, notes, geolocation) the auditor attached. Your job is to turn that raw list into classified, deduplicated, recurrence-aware findings the `action-plan` skill can act on. You do not score the inspection (that's the inspection skill) and you do not write the 5W2H items (that's action-plan) — you produce the findings that feed both.

## What this skill does

1. **Anchor severity to the profile, then confirm the effective severity.** For each non-conformant item, pull its domain and default criticality from the checklist item and the profile's `## What we audit — domains in scope` table (Critical / High / Medium / Low). That weight is the **floor**. Context can make a finding worse than its checklist tier — an exposed live conductor in a wet area, a blocked fire exit during occupancy, a pest sighting in a food-prep zone. When context warrants, **escalate the severity and record the justification in the finding** ("checklist tier High; raised to Critical because [what you observed]"). You may never DOWNGRADE a finding below the checklist's floor without an explicit, recorded reason from the auditor or reviewer — and even then the reason is written into the finding, not applied silently. When in doubt, keep the floor.

2. **Analyze photo evidence when it's attached.** This is the differentiator over a plain red-X checklist. For each finding with a photo:
   - **Describe what is actually visible** in the frame — the object, its condition, its context. Plain, factual language.
   - **State whether the photo corroborates the non-conformity** the auditor recorded ("photo confirms the extinguisher gauge reads in the red zone") or whether it's ambiguous/doesn't show the issue ("photo shows the panel but the reported grounding fault isn't visible in frame — treat as unverified for the specific defect").
   - **Surface additional hazards visible in the same frame** that weren't on the checklist — a frayed cord next to the reported spill, an obstructed aisle behind the reported item. Raise each as a **new candidate finding** (clearly labeled "candidate — not on checklist") for the auditor to confirm, with its own domain and provisional severity.
   - If **no photo** is attached, mark the finding `unverified` and note that evidence is missing. Unverified is a state, not a downgrade — the finding still carries its severity; it just isn't corroborated.

3. **Classify each finding** with a consistent shape:
   - a clear one-line description of the non-conformity;
   - the effective **severity tier** (with the escalation justification if raised);
   - the affected **domain** (from the profile table);
   - the **regulation / standard reference** if the checklist item carried one (e.g. an NR clause, an ISO clause, a sanitary-code article) — recorded **as an aid to the reviewer, never as a compliance ruling**;
   - a short **probable-root-cause hypothesis** ("likely missed on the last maintenance cycle," "training gap — staff unaware of the storage rule," "worn part past service life"). Label it a hypothesis; it is a starting point for the action plan, not a determination.

4. **Deduplicate and group related findings.** Within one inspection, cluster findings that share a root cause or a fix so a single action plan can cover them — three separate "missing guard" items on the same production line are one cluster, not three action items. Note the grouping explicitly (`cluster: line-2-guarding`) and keep the individual findings visible inside the cluster so nothing is lost in aggregation.

5. **Check the recurrence signal.** For each finding, read prior inspection records for the same unit under `~/.claude/plugins/config/claude-for-legal/field-audit/inspections/<YYYY>/`. If the same item (by checklist item + unit) has appeared on recent inspections, flag the finding as **likely-recurring** and note when it last appeared. This is a signal, not a verdict — the profile's `## Recurrence policy` sets the actual thresholds, and the `recurrence-monitor` agent makes the systemic call. Flagging here lets the `action-plan` skill and the agent treat a repeat offender as a process problem, not a one-off.

6. **Output a structured findings list ready for `action-plan`.** Emit each finding with the fields from step 3 plus:
   - a **suggested owner** per the profile's `## Action plan defaults → Default owner by domain`;
   - a **suggested SLA** per `Default deadline (SLA) by criticality`;
   - the recurrence flag and the cluster id where they apply;
   - the evidence state (`verified` / `unverified` / `candidate`).

   These are *suggestions* the action-plan skill can override; you fill the gaps so the auditor isn't retyping owners and deadlines in the field. The findings are stored inside the inspection record; once `action-plan` creates the 5W2H items, they also land in `~/.claude/plugins/config/claude-for-legal/field-audit/action-plans/action-log.yaml`.

## Output shape

Per finding (terse — the auditor may be one-handed and offline):

```yaml
- id: nc-003
  item: "checklist item ref"
  domain: safety
  description: "Fire exit on the east dock blocked by stacked pallets."
  severity: Critical           # checklist floor: High — raised (see justification)
  severity_justification: "Exit obstructed during a staffed shift; egress compromised."
  regulation_ref: "NR-23 (aid to reviewer — not a compliance ruling)"
  root_cause_hypothesis: "No designated pallet staging area near the dock."
  evidence: verified            # verified | unverified | candidate
  photo_note: "Photo shows ~6 stacked pallets fully across the marked exit path."
  recurrence: likely-recurring  # last seen 2026-05 inspection, same unit
  cluster: east-dock-egress
  suggested_owner: "unit safety officer"    # per profile domain default
  suggested_sla: "24h"                       # per profile criticality SLA
```

Group candidate findings (hazards you saw in a photo that weren't on the checklist) under a clearly separate `candidate_findings:` list so the auditor confirms them before they become action items.

## Guardrails

- **Evidence integrity.** Describe only what is actually visible in the photo. Never infer a fact the image doesn't show, never fill in a detail you expect to be there, never fabricate a description for a photo you can't read. If the image is blurry, dark, or ambiguous, say so and mark the finding `unverified` for the disputed detail. A missing or unreadable photo makes an item unverified — never conformant. Never alter, re-timestamp, or re-describe evidence.
- **Severity is a ratchet.** It may be **raised** with a recorded justification. It may not be **silently lowered** — any downgrade below the checklist floor requires an explicit recorded reason, and absent that reason the floor holds. Carry the checklist tier as the severity floor into the findings list so a downstream skill can't quietly demote it.
- **Regulation references are aids, not determinations.** A mapped NR / ISO / sanitary-code reference helps a responsible reviewer locate the standard. It is not a ruling that the site is or isn't compliant. This tool does not certify compliance — the qualified professional owns that conclusion (see `## Shared guardrails` in the profile). Present references as pointers, not findings of law.
- **Root cause is a hypothesis.** Label it as such. The action-plan and recurrence-monitor refine it; you seed it.
