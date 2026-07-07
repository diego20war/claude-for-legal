# Field Audit Plugin

AI-native field audit and inspection: build smart checklists, run guided inspections with evidence and scoring, turn every finding into a 5W2H action plan, watch deadlines, catch recurring problems, and read the executive BI narrative from your accumulated data. A **Checklist Fácil-class** tool where Claude does the building, the analysis, and the reporting — not just the recording.

**Every output is a draft for a responsible person to review — not a compliance certification.** The plugin does the work: generates the checklist, walks the inspection, analyzes the evidence, drafts the corrective actions, writes the report. A qualified reviewer signs off on the compliance conclusion. Where an item maps to a regulation (an NR, an ISO clause, a sanitary code), that mapping is an aid to the reviewer's judgment, never a legal determination. Evidence is never altered or inferred — a finding without a photo is *unverified*, not *conformant*.

## What makes it better than a classic checklist app

Traditional field-audit software makes *you* build the checklist, type the action plan, and read the charts. This plugin inverts that:

| Classic tool | This plugin |
|---|---|
| You hand-build a checklist from ~150 settings | Claude **generates** it from a description, a regulation, or an existing PDF |
| A failed item is a red X | Claude **analyzes the photo evidence**, classifies severity, and hypothesizes root cause |
| You type each 5W2H plan | Claude **auto-drafts** the full 5W2H per finding, with owner and SLA from your profile |
| Charts you interpret yourself | Claude **writes the executive narrative** — what's improving, what's at risk, what to do this week |
| Repeat findings pile up | The recurrence monitor turns "same problem again" into a **proposed process fix** |

## Who this is for

| Role | Primary workflows |
|---|---|
| **Field auditor / inspector** | Run inspections, capture evidence, close action items |
| **Operations / quality manager** | Build checklists, read insights, drive action plans to closure |
| **Compliance / EHS lead** | Map audits to standards (NR, ISO, sanitary), watch overdue corrections |
| **Franchise / multi-unit consultant** | Standardize what's checked, rank units, catch fleet-wide drift |

## First run: the cold-start interview

On first use, the plugin interviews you — ten to fifteen minutes, conversational — to learn your operation: what you audit, which standards govern each domain, how you score a visit, who fixes what and how fast, and what a recurring problem should trigger. Hand it your existing checklists, SOPs, and unit list and it starts from your reality, not a generic template.

It writes what it learns to `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md` — a plain-English profile every skill reads before doing anything. You edit the document, not a config file.

```
/field-audit:cold-start-interview
```

## Commands

| Command | Does |
|---|---|
| `/field-audit:cold-start-interview` | Run (or re-run) the cold-start interview |
| `/field-audit:checklist-builder [description \| regulation \| PDF]` | Generate a smart checklist with conditional questions, weights, and evidence rules |
| `/field-audit:inspection [checklist] [--unit <slug>]` | Run a guided field inspection: evidence, proof-of-visit, offline-friendly, scored |
| `/field-audit:action-plan [inspection id \| --open \| --overdue \| --close <id>]` | Auto-draft and manage 5W2H corrective actions to closure |
| `/field-audit:insights [--period <p>] [--unit <slug>] [--format brief\|full\|csv]` | KPIs, unit ranking, recurring findings, and the executive narrative |

## Skills

| Skill | Purpose |
|---|---|
| **cold-start-interview** | First-run interview that writes your practice profile and seeds the data model |
| **checklist-builder** | Generates smart, weighted checklists from a description, a standard, or an existing PDF |
| **inspection** | Walks a checklist in the field, captures evidence and proof-of-visit, scores the visit |
| **nonconformity-review** | *(internal)* Classifies findings, analyzes photo evidence, checks recurrence signal |
| **action-plan** | Auto-drafts 5W2H corrective actions; manages assignment, evidence-gated closure, escalation |
| **insights** | Computes KPIs and unit rankings and writes the executive audit narrative |

## Interactive commands vs. scheduled agents

The commands above run when you invoke them. The agents below run on a schedule — for what moves while you're not looking:

| Agent | What it watches | Default cadence |
|---|---|---|
| **deadline-watcher** | Open 5W2H action items — surfaces due-soon/overdue and drives escalation per your profile | Daily |
| **recurrence-monitor** | Findings that keep coming back — proposes a systemic fix (SOP edit, new checklist item, training) | Weekly |

## Data model

Everything lives under your config directory, in plain files you can read and edit:

```
~/.claude/plugins/config/claude-for-legal/field-audit/
  CLAUDE.md                      # your practice profile
  units.yaml                     # the sites/stores/units being audited
  checklists/<slug>.md           # one file per checklist template
  inspections/<YYYY>/<id>.md     # one file per completed inspection
  action-plans/action-log.yaml   # open + closed 5W2H corrective actions
```

No lock-in: your checklists, inspections, and action plans are Markdown and YAML on disk.
