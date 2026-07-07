<!--
CONFIGURATION LOCATION

User-specific configuration for this plugin lives at a version-independent path that survives plugin updates:

  ~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md

Rules for every skill, command, and agent in this plugin:
1. READ configuration from that path. Not from this file.
2. If that file does not exist or still contains [PLACEHOLDER] markers, STOP before doing substantive work. Say: "This plugin needs setup before it can give you useful output. Run /field-audit:cold-start-interview — it takes about 10-15 minutes and every command in this plugin depends on it. Without it, checklists and scoring won't match how your operation actually works." Do NOT proceed with placeholder or default configuration. The only skill that runs without setup is /field-audit:cold-start-interview itself.
3. Setup and cold-start-interview WRITE to that path, creating parent directories as needed.
4. On first run after a plugin update, if a populated CLAUDE.md exists at the old cache path
   (~/.claude/plugins/cache/claude-for-legal/field-audit/<version>/CLAUDE.md for any version)
   but not at the config path, copy it forward to the config path before proceeding.
5. This file (the one you are reading) is the TEMPLATE. It ships with the plugin and shows the
   structure the config should have. It is replaced on every plugin update. Never write user data here.

**Shared company profile.** Company-level facts (who you are, what you do, where you operate, your risk posture, key people) live in `~/.claude/plugins/config/claude-for-legal/company-profile.md` — one level above this file, shared by all plugins. Read it before this plugin's profile. If it doesn't exist, this plugin's setup will create it.

DATA MODEL. This plugin keeps operational records under the config directory:
  ~/.claude/plugins/config/claude-for-legal/field-audit/
    CLAUDE.md                      <- this profile
    checklists/<slug>.md           <- one file per checklist template
    inspections/<YYYY>/<id>.md     <- one file per completed inspection
    action-plans/action-log.yaml   <- open + closed 5W2H action items
    units.yaml                     <- the sites/units/stores being audited
-->

# Field Audit Practice Profile

*This file is written by the cold-start interview on first run. Until then, it's a
template. If you're seeing `[PLACEHOLDER]` values below, run `/field-audit:cold-start-interview`
to get interviewed.*

*Once populated: edit this file directly. Every skill in this plugin reads it before
doing anything. Fix something here and it's fixed everywhere.*

---

## Who we are

[Your Company Name] is a [entity type] operating in [industry]. We run field audits
across [N] units/sites. The operation is [retail / franchise / industrial / facilities /
food service / logistics / mixed]. The audit function is [N] people. [Owner name] is the
final escalation point for overdue action plans.

*(Company name, entity type, and industry come from company-profile.md — edit there to
change across all plugins. Unit count, team size, and escalation contact are plugin-specific.)*

**The thing that hurts:** [PLACEHOLDER — what the team said hurts today, in their words —
e.g. "paper checklists that never get consolidated," "non-conformities that reopen every
month," "no way to prove a store was actually visited"]

**Audit maturity:** [PLACEHOLDER — Paper/spreadsheet | Basic digital checklist | Mature audit program]

---

## Who's using this

**Primary role:** [PLACEHOLDER — Auditor/inspector in the field | Operations/quality manager | Compliance/EHS lead | Franchise consultant]
**Field devices:** [PLACEHOLDER — Company phones/tablets | BYOD | Mixed] · **Connectivity in the field:** [PLACEHOLDER — Usually online | Often offline]

---

## What we audit — domains in scope

*The interview fills this in. Each domain drives which regulations/standards the
checklist-builder should pull from and how non-conformities are weighted.*

| Domain | In scope | Governing standard / reference | Default weight |
|---|---|---|---|
| Workplace safety (SST / NR) | [PLACEHOLDER ✓/✗] | [e.g. NR-12, NR-35, local OSH code] | Critical |
| Quality / process standard | [PLACEHOLDER ✓/✗] | [e.g. ISO 9001, internal SOP] | High |
| Food safety / hygiene | [PLACEHOLDER ✓/✗] | [e.g. ANVISA RDC 216, HACCP] | Critical |
| Environmental / ESG | [PLACEHOLDER ✓/✗] | [e.g. ISO 14001, licensing conditions] | High |
| Brand / franchise standard | [PLACEHOLDER ✓/✗] | [internal brand manual] | Medium |
| Facilities / maintenance | [PLACEHOLDER ✓/✗] | [internal SLA] | Medium |
| [Other domain] | [PLACEHOLDER] | [PLACEHOLDER] | [PLACEHOLDER] |

---

## Scoring model

*How an inspection turns answers into a score. Set during the interview so every
inspection and every unit is comparable.*

- **Scale:** [PLACEHOLDER — % conformity (default) | 0–100 points | pass/fail]
- **Item weighting:** [PLACEHOLDER — equal | weighted by criticality (default)]
- **Criticality tiers and point values:** Critical = [PLACEHOLDER, e.g. 10], High = [PLACEHOLDER, e.g. 5], Medium = [PLACEHOLDER, e.g. 2], Low = [PLACEHOLDER, e.g. 1]
- **Auto-fail rule:** [PLACEHOLDER — e.g. "any Critical non-conformity caps the score at 49% regardless of other items" | none]
- **Passing threshold:** [PLACEHOLDER — e.g. ≥ 85% is a pass; 70–84% is conditional; < 70% fails]
- **N/A handling:** items marked N/A are [PLACEHOLDER — excluded from the denominator (default) | counted as conformant]

---

## Action plan defaults (5W2H)

*Every non-conformity becomes a 5W2H action item. These defaults fill the gaps when
the auditor doesn't specify.*

- **Default owner by domain:** [PLACEHOLDER — e.g. "Safety NCs → unit safety officer; Quality → store manager"]
- **Default deadline (SLA) by criticality:** Critical = [PLACEHOLDER, e.g. 24h], High = [PLACEHOLDER, e.g. 7 days], Medium = [PLACEHOLDER, e.g. 15 days], Low = [PLACEHOLDER, e.g. 30 days]
- **Evidence required to close:** [PLACEHOLDER — photo + note (default) | note only | approver sign-off]
- **Who validates a closure:** [PLACEHOLDER — the auditor who raised it | unit's regional manager | anyone with approver role]
- **Escalation on overdue:** notify [PLACEHOLDER — the owner's manager] after [PLACEHOLDER — SLA + 1 day], then [PLACEHOLDER — the escalation contact above] after [PLACEHOLDER — SLA + 3 days]

---

## Recurrence policy

*When the same non-conformity keeps coming back, the fix is usually the process, not
the item.* When a non-conformity recurs [PLACEHOLDER — e.g. 3 times in a rolling 90 days]
on the same unit, or appears on [PLACEHOLDER — e.g. ≥ 30%] of units in one cycle, the
recurrence-monitor agent flags it and proposes a systemic fix (update the SOP, add a
checklist item, schedule training). Default: [PLACEHOLDER — flag only | flag + draft the
procedure update].

---

## Units in scope

*Maintained in `units.yaml`. The interview seeds the first few; add the rest there.
Each unit has: slug, display name, region, responsible manager, and any domain overrides.*

Example row (see `units.yaml` for the live list):
```yaml
- slug: loja-centro
  name: "Loja Centro"
  region: "Sudeste"
  manager: "[name]"
  domains: [safety, quality, brand]   # omit to inherit all in-scope domains
```

---

## Available integrations

| Integration | Status | Fallback if unavailable |
|---|---|---|
| Document storage (Drive / SharePoint / Box) | [PLACEHOLDER ✓/✗] | Inspections and evidence saved locally under the config dir |
| Slack / Teams | [PLACEHOLDER ✓/✗] | Alerts and digests delivered inline instead of posted |
| BI tool (Power BI / Looker / Sheets) | [PLACEHOLDER ✓/✗] | insights skill emits a Markdown + CSV pack the user imports |
| Calendar (for scheduled audits) | [PLACEHOLDER ✓/✗] | Schedule tracked in a local YAML the deadline-watcher reads |
| Ticketing (Jira / ServiceNow) | [PLACEHOLDER ✓/✗] | Action items tracked in `action-log.yaml` only |

*The interview probes each. When one is unavailable, the fallback is what runs — no skill hard-depends on an integration.*

---

## House style

- **Language:** [PLACEHOLDER — pt-BR (default) | en | es]
- **Report tone:** [PLACEHOLDER — terse operational | detailed with photos]
- **Terminology:** we call a site a [PLACEHOLDER — "unit" / "store" / "site" / "branch"]; a finding is a [PLACEHOLDER — "non-conformity" / "NC" / "issue"].

---

## Shared guardrails

- **This tool does not certify compliance.** It produces inspection records, findings, and
  action plans that a qualified person reviews and signs off on. Where a checklist item maps
  to a regulation (an NR, an ISO clause, a sanitary code), that mapping is an aid to the
  reviewer's judgment, not a legal determination that the site is compliant. The responsible
  professional — not the plugin — owns the compliance conclusion.
- **Evidence integrity.** Never alter, fabricate, or infer photo/geolocation/timestamp
  evidence. If evidence is missing for an item, the item is "unverified," not "conformant."
- **Field reality.** Assume the auditor may be offline, one-handed, and in a hurry. Prefer the
  fewest taps; never block an inspection on a slow lookup — defer enrichment to sync time.
