---
name: insights
description: >
  Read the accumulated inspection and action-plan data and write the executive narrative —
  what's improving, what's slipping, which units are at risk, and what to do this week — not
  just charts. Computes conformity trend, pass rate, coverage, action-item throughput, overdue
  rate, time-to-close, critical NCs, and a unit ranking, then grounds a short executive read in
  those numbers. Emits a Markdown report plus a CSV pack for your BI tool when one is
  configured. Use when the user says "how are we doing", "audit dashboard", "compliance report",
  "insights", "relatório", "ranking de unidades", "monthly audit digest", or asks for the
  numbers across units over a period.
argument-hint: '[--period <last-30d|month|quarter>] [--unit <slug>] [--domain <name>] [--format brief|full|csv]'
---

# /field-audit:insights

This is the BI module. Checklist Fácil gives you Power BI dashboards; this gives you the read of
the dashboard — Claude looks at the inspection and action-plan records you've accumulated and
tells you, in a few honest sentences grounded in numbers, whether the operation is getting
better or worse and what to do about it this week. Charts show the shape; this writes the story.

## Instructions

1. **Load `~/.claude/plugins/config/claude-for-legal/field-audit/CLAUDE.md`.** If it doesn't
   exist or still contains `[PLACEHOLDER]` markers, STOP. Say: "I can't report on data that isn't
   configured yet. Run `/field-audit:cold-start-interview` first — it sets your units, domains,
   scoring model, and BI/Slack integrations, and this skill reads all of them to know what to
   compute and where to send it." Do not proceed with defaults or invented numbers. Also read
   `~/.claude/plugins/config/claude-for-legal/company-profile.md` for company context and the
   profile's `## House style` → language (default pt-BR), report tone, and what you call a unit
   and a finding — use that vocabulary throughout the output.

2. **Scope the report from the args.** Defaults: `--period last-30d`, all units, all in-scope
   domains, `--format brief`. `--period month` = current calendar month; `--quarter` = current
   quarter. `--unit <slug>` narrows to one unit (validate against `units.yaml`; if unknown, list
   the valid slugs and ask). `--domain <name>` narrows to one in-scope domain. Always compute and
   state the **prior comparable period** too (previous 30 days / previous month / previous
   quarter) so every trend has a baseline. Name the exact date window in the output header.

3. **Read the data.** Inspections live in
   `~/.claude/plugins/config/claude-for-legal/field-audit/inspections/<YYYY>/` (one file per
   completed inspection — read the year folders the period spans). Action items live in
   `~/.claude/plugins/config/claude-for-legal/field-audit/action-plans/action-log.yaml` (open and
   closed 5W2H items). Read `units.yaml` for the unit list, regions, and managers so you can name
   units the ranking is missing. If a file or folder is absent, that's a data gap, not a zero —
   handle it under step 8, don't silently treat it as "no non-conformities."

4. **Compute the core KPIs — every one traceable to a record:**
   - **Average conformity score** for the period, using the profile's `## Scoring model` scale,
     and its **trend** vs the prior period (delta in points, with direction).
   - **Pass rate** — share of inspections at or above the profile's passing threshold (and the
     conditional band if the profile defines one).
   - **Coverage** — inspections done vs planned. If a schedule (calendar integration or local
     schedule YAML) defines planned audits, use it; if not, say coverage is unmeasured and report
     only inspections done, per unit.
   - **Action items:** open vs closed in the period, **overdue rate** (open items past their
     5W2H SLA deadline ÷ open items), and **average time-to-close** (closed date − raised date)
     — bucket by criticality, since Critical and Low carry different SLAs.
   - **Critical non-conformities** raised in the period, and how many are still open.
   - **Unit ranking** — best→worst by average conformity score, each with a **movement arrow**
     (↑ / ↓ / → vs its own prior-period score) and a one-word state (improving / slipping /
     steady). Exclude a unit from ranking claims if it has too few inspections to rank — list it
     as "unranked, thin data," don't slot it in.

5. **Find the top recurring non-conformities across the fleet.** Group non-conformities by item
   (or item text where IDs differ) and count how often each recurs and on which units. Rank the
   top N. This is the signal that a *process* needs fixing, not a single item — a guard missing on
   one unit is a finding; the same guard missing on six units is an SOP or training gap.
   Cross-reference `## Recurrence policy` in the profile: if a non-conformity has crossed the
   profile's recurrence threshold (N times in the rolling window, or ≥ the unit-percentage on one
   cycle), mark it as **policy-triggered** and note that `/field-audit:recurrence-monitor` should
   propose the systemic fix — don't invent the fix here.

6. **Write the narrative — the differentiator. Ground every claim in a number; no vague praise.**
   - **Headline (1-2 sentences):** are we improving or slipping, and by how much? "Fleet
     conformity is 87.2%, up 3.1 points from last month; pass rate rose from 78% to 84%." If the
     honest headline is "flat" or "down," say that plainly.
   - **Going right (2-4 items):** each tied to a number and, where possible, a unit or domain —
     "Loja Centro closed all 4 critical NCs within SLA; food-safety conformity up 6 pts fleet-wide."
   - **Risks / red flags (2-4 items):** each names the specific unit(s) and/or domain and the
     number that makes it a flag — "Overdue rate on safety NCs is 41% (9 of 22), concentrated in
     the Nordeste region; Unidade Recife hasn't cleared a critical item in 34 days."
   - **Do this week (a short action list):** concrete, owner-oriented, drawn from the flags —
     "Escalate Recife's 3 overdue critical NCs to [escalation contact per profile]; schedule the
     2 units with zero inspections this period." Prefer the operational move over the analytical
     observation.
   Keep it a short executive read — the person skims it in two minutes and knows what to do. No
   praise that isn't backed by a metric; no risk stated without the unit and the number.

7. **Produce the output in the requested format:**
   - **`brief`** (default): the narrative from step 6 + a small KPI table (score & trend, pass
     rate, coverage, open/closed items, overdue rate, avg time-to-close, critical NCs).
   - **`full`**: everything in `brief`, plus a **per-unit breakdown** (the ranking with each
     unit's score, trend arrow, open/overdue items, last-inspection date), a **per-domain
     breakdown** (score and NC count by domain), and the **recurring-NC table** from step 5
     (item · # occurrences · units · policy-triggered?).
   - **`csv`**: emit CSV files the user imports into their BI tool. Define these columns —
     - `kpi_summary.csv`: `period_start,period_end,scope,avg_score,score_delta,pass_rate,inspections_done,inspections_planned,items_open,items_closed,overdue_rate,avg_time_to_close_days,critical_ncs_open`
     - `unit_ranking.csv`: `rank,unit_slug,unit_name,region,avg_score,prior_score,delta,movement,inspections,items_open,items_overdue,last_inspection_date,ranked`
     - `recurring_ncs.csv`: `item_id,item_text,domain,occurrences,units,cycles,policy_triggered`
     Write them under the config dir (e.g. `.../field-audit/reports/<period>/`) and tell the user
     the paths. Keep one row per entity, ISO dates, scores as numbers not strings.

8. **Route the delivery per the profile's integrations.** Read `## Available integrations`.
   - **BI tool ✓** (Power BI / Looker / Sheets): offer to push the CSV pack to it; if you can't
     push directly, produce the CSVs and tell the user exactly where they are to import.
   - **Slack / Teams ✓**: offer to post the `brief` narrative to the configured channel (keep it
     tight — headline, top flag, "do this week"). Ask before posting; a compliance read is not
     something to broadcast unprompted.
   - **Neither**: deliver inline — Markdown report + the CSV pack — which is the fallback the
     profile names for the BI tool. No skill hard-depends on an integration.

9. **Be honest about data gaps — this is a guardrail, not a footnote.** Before presenting any
   fleet number, check the denominator. If coverage is low, if a unit hasn't been inspected in
   the period, or if the fleet score rests on only a handful of inspections, say so *up front* and
   lower the confidence of the read. A 92% "fleet" score computed from two inspections at one
   unit is not fleet truth — label it as thin and name the units missing from the sample. List
   every in-scope unit with zero inspections in the period explicitly; a silent omission reads as
   "all good" when it means "we didn't look." State the coverage fraction next to the headline
   score so the reader calibrates on their own.

## Guardrails

- **Every number traces to an inspection or action record.** No estimated, illustrative, or
  filled-in metrics. If a KPI can't be computed because the data isn't there, report it as
  "not computable — [what's missing]," never as a plausible-looking figure. A fabricated metric in
  an audit report is worse than an absent one.
- **Flag thin data before you present it.** Low coverage, few inspections, or a stale unit lowers
  confidence in the whole read — say so next to the number, not in a closing caveat the reader
  skips. State denominators; a rate off a tiny base is a signal about the sample, not the fleet.
- **A low score is an operational signal, not a compliance verdict.** This report tells a
  responsible manager where to look and what to fix this week. It does not certify that a unit is
  or isn't compliant with any regulation — the responsible professional owns that conclusion.
  Frame flags as "look here / act here," not "this unit is non-compliant."
- **Respect house-style language and vocabulary.** Write in the profile's language (default
  pt-BR), match its report tone (terse operational vs. detailed), and use the words it uses for a
  unit and a finding. The user should read this in their own house style, not a generic template.

## Next step

After delivering, offer the natural follow-through:

> Report ready for [period] — fleet score [X]% ([trend]), [N] units flagged. Want me to
> post the brief to [Slack channel per profile], push the CSV pack to [BI tool], or open the
> recurring-NC list with `/field-audit:recurrence-monitor` so it can draft the systemic fix for
> the item that's now policy-triggered?
