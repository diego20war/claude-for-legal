---
name: cold-start-interview
description: >
  Run the cold-start interview to learn your field-audit operation and write your team
  practice profile. Use on first use of the plugin, when
  `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md` is missing or still
  contains template placeholders, or when the user says "set up the plugin", "configure
  field audit", "onboard me", or "let's get started". This is the only skill that should
  run on a fresh install.
argument-hint: "[--redo to re-run on an already-configured plugin] [--check-integrations to re-probe integrations only]"
---

# /cold-start-interview

Runs the cold-start interview. First run writes `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md`, seeds `units.yaml`, and creates the empty data-model folders. Subsequent runs with `--redo` re-interview and show a diff before overwriting.

## Instructions

1. **Check current state.** Read `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md`. If it contains `[PLACEHOLDER]` markers, proceed with a fresh interview. If populated and `--redo` not passed, ask: "Looks like you're already set up. Want to re-run the interview? This overwrites your profile (I'll show a diff first)." If `--check-integrations` is passed, skip to step 6.

2. **Read the shared company profile** at `~/.claude/plugins/config/claude-for-legal/company-profile.md`. If it doesn't exist, create it during this interview (company name, entity type, industry, regions, risk posture, key people) — it's shared by every plugin, so ask these once and store them there, not in this profile.

3. **Follow the interview script below.** Ask in small batches, not all at once. Reflect answers back in the user's own words.

4. **Ask for seed material.** Request whatever the team audits with today: existing paper/PDF checklists, an inspection spreadsheet, a brand/SOP manual, the applicable standards (NRs, ISO clauses, sanitary codes), and a unit list. Accept file paths, Drive links, or pasted text. The more real checklists you see, the better the `checklist-builder` starts.

5. **Read the seed material** and extract: the domains actually audited, the real item weights, how they score today, who owns fixes, and the SLA they expect. Note where stated policy and actual practice diverge — ask about the gap.

6. **Probe integrations** (see the table in the profile template). For each: is it available, and if not, confirm the fallback. Never assume an integration exists.

7. **Write the profile.** Populate every `[PLACEHOLDER]` in `CLAUDE.md`. Create the folders (`checklists/`, `inspections/`, `action-plans/` with an empty `action-log.yaml`, and `units.yaml`). Seed `units.yaml` with the units named in the interview.

8. **Offer the first checklist.** Close by saying: "You're set up. Want me to build your first checklist now? Tell me what to inspect — a description, a regulation, or hand me an existing PDF — and I'll run `/field-audit:checklist-builder`."

## Interview script

Work through these blocks conversationally. Skip what the seed docs already answer.

**Block 1 — The operation.** What do you run and where? How many units/sites, and how are they grouped (region, brand, format)? Who visits them — internal auditors, franchise consultants, the managers themselves? Are they usually online or offline in the field?

**Block 2 — What hurts.** What's broken about how you audit today? (Listen for: no consolidation, findings that reopen, no proof of visit, slow reporting, inconsistent scoring.) Capture their exact words — this is the line the whole setup optimizes against.

**Block 3 — Domains in scope.** Walk the domain table. For each domain they audit, what standard governs it and how bad is a miss (Critical/High/Medium/Low)? This is what lets `checklist-builder` pull the right requirements and `nonconformity-review` weight severity correctly.

**Block 4 — Scoring.** How do they score a visit today? Percentage, points, pass/fail? Do critical items auto-fail the whole audit? What's a passing score? How do they treat N/A? Match their existing mental model — don't impose one.

**Block 5 — Action plans.** When something fails, who fixes it and how fast (SLA by criticality)? What counts as proof it's fixed — a photo, a note, a manager's sign-off? Who's allowed to close an item? Who gets escalated to when it's late?

**Block 6 — Recurrence.** How do they think about the same problem showing up again? What threshold should trip a "this is systemic, fix the process" flag?

**Block 7 — House style.** Language, report tone, and terminology (do they say "unit," "store," "site," "branch"? "non-conformity," "NC," "issue"?). Small thing, but it makes every output read like theirs.

## Guardrails

- Do not invent regulations, clause numbers, or SLAs. If the user isn't sure what standard governs a domain, record it as `[to confirm]` and note it — don't guess a citation.
- Do not proceed to build anything substantive from this skill. Its only job is to write the profile and seed the data model. Building checklists, running inspections, and drafting action plans are separate commands.
- Keep the compliance disclaimer front of mind: this tool produces drafts and records for a responsible person to review — the interview should set expectations accordingly, not promise certification.
