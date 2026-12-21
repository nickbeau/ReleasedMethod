---
---

# Management Reporting

**Management reporting** is essential for tracking progress, anticipating issues, and communicating project health to stakeholders — whether that’s internal leadership, external investors, or delivery teams. Done right, it provides not just status updates, but actionable insight.

---

This chapter covers reporting on the delivery project itself. If you are replacing reporting **inside** a live product, use the [reporting replacement playbook](operating-live-products.md#replace-reporting-without-changing-its-meaning) to preserve definitions, access and exports.

## Key Outcomes

Management reporting should produce a clear picture of how the project is progressing. Core outputs include:

- **[Burndown](#burndown-charts)** – Visualises how fast work is being completed versus total effort remaining.
- **[Test & Regression Rates](#test--regression-rates)** – Reflects code stability and testing rigour over time.
- **[Development Cadence](#development-cadence)** – Shows the team’s delivery rhythm and any variation.
- **[Estimated Dates](#estimated-dates)** – Forecasts for milestones and key deliverables.
- **[Cost & Duration](#cost--duration)** – Tracks budget versus burn and projected completion time.

---

## How to Report

The best reports combine numbers, visuals, and trends in a way that’s quick to grasp and hard to ignore. Use charts and concise commentary over spreadsheets full of noise.

A strong weekly management pack usually answers five questions:

| Question | Primary signal | Why it matters |
|----------|----------------|----------------|
| Are we burning down the agreed scope? | Burndown trend | Shows whether delivery is ahead, on, or behind plan |
| Is quality improving or degrading? | Test pass rate, regression rate, defect age | Surfaces risk before it becomes customer pain |
| Is the team flowing smoothly? | Throughput, cycle time, blocked work | Highlights delivery friction and coordination issues |
| When are we likely to finish? | Forecast range and confidence | Helps stakeholders make planning decisions early |
| What will it cost? | Burn rate, estimate to complete, estimate at completion | Keeps commercial decisions grounded in evidence |

---

### Burndown Charts

Burndown charts are a staple of agile delivery — and for good reason. They offer a fast, intuitive view of progress over time.

Key elements:

- **Total Effort (Y-Axis)** – Work remaining, often measured in story points or hours.
- **Time (X-Axis)** – Iterations, sprints, or calendar days.
- **Velocity** – Average rate at which the team completes work.
- **Remaining vs Completed** – Visually shows if you’re on track or falling behind.
- **Projected Completion** – Based on current trend lines.

> ✅ **Tip:** Use a running average for velocity rather than a per-sprint measure to smooth out anomalies.

📄 Sample burndown spreadsheet: [Download here](http://www.agilenutshell.com/assets/Sample-Burndown.xls)

---

### Test & Regression Rates

Tracking test and regression metrics helps keep quality visible — not just a “dev problem.”

Report on:

- **Test coverage:** Track coverage of important behaviour and risks. A larger test count alone does not demonstrate quality.
- **Bug Trends** – Track open bugs, fix rates, and age of unresolved issues.
- **Zero-Bug Bounce** – A milestone where all known issues are cleared (if only briefly).
- **Regression Rate** – How often new changes break previously working features. Lower = healthier codebase.

> A rising regression rate warrants investigation. Check the definition and data first, then examine recent changes, test reliability and underlying causes before choosing a response.

Useful measures to include:

| Measure | What to track | Healthy signal |
|---------|---------------|----------------|
| Automated test pass rate | Percentage of CI runs passing cleanly | Stable or improving |
| Regression rate | Reopened bugs or new bugs caused by recent changes | Flat or declining |
| Defect escape rate | Defects found after release | Low and trending down |
| Defect aging | How long bugs stay open | Shortening over time |
| Coverage of critical flows | Tests around revenue, security, and core customer journeys | Prioritised before edge-case coverage |

Use commentary alongside the chart. A raw number is not enough. Call out what changed, what caused it, and what you are doing next. For example:

- "Regression rate lifted after the payment refactor, so we added contract tests around checkout."
- "Defect aging dropped after triage moved to twice weekly, which means the team is clearing quality debt faster."

---

### Development Cadence

Development cadence is the rhythm of delivery. It shows whether the team is shipping in a steady, sustainable pattern or lurching between bursts of activity and long stalls.

Report on:

- **Throughput** – Stories, tickets, or meaningful slices completed in a period.
- **Cycle Time** – How long work takes from active development to done.
- **Lead Time** – How long it takes from commitment to delivery.
- **Blocked Time** – Time lost to dependencies, approvals, or waiting for feedback.
- **Review Turnaround** – How quickly pull requests, designs, or test results are reviewed.

The real value is in the trend, not the absolute number. If throughput is flat but blocked time is rising, you have an operational bottleneck. If throughput spikes but regression spikes with it, you may be trading quality for speed.

Visuals that work well:

- Run chart of throughput by sprint or week
- Cycle-time trend with median and outliers
- Stacked chart showing active work versus blocked work

> ✅ **Tip:** Pair cadence metrics with WIP limits. High work-in-progress often looks busy while quietly slowing everything down.

---

### Estimated Dates

Estimated dates should be treated as forecasts, not promises carved in stone. The goal is to help stakeholders decide, not to create false certainty.

Good date reporting includes:

- **A forecast range** – Best case, likely case, and worst case where appropriate.
- **Confidence level** – High, medium, or low confidence based on what is known.
- **Scope assumption** – What is included in the forecast and what is not.
- **Dependency status** – Any external approvals, vendors, or teams that can move the date.
- **Last change note** – Why the date moved since the previous report.

When you report a milestone date, also report the mechanism behind it:

| Forecast input | What it tells management |
|----------------|--------------------------|
| Current velocity | Whether the team can sustain the planned delivery pace |
| Remaining scope | How much is still genuinely left to do |
| Known risks | Which events could shift the date materially |
| Decision deadlines | The latest point at which scope, funding, or staffing changes can help |

This keeps estimates honest. "30 September" is weak reporting. "30 September, medium confidence, assuming partner API access lands this sprint" is useful reporting.

---

### Cost & Duration

Cost and duration reporting connects delivery progress to commercial reality. Leadership should be able to see how much has been spent, what remains, and whether the current path is still viable.

Track:

- **Burn Rate** – Spend per sprint, month, or release cycle.
- **Budget Consumed** – Percentage of the approved budget already used.
- **Estimate to Complete (ETC)** – Additional cost required to finish the remaining scope.
- **Estimate at Completion (EAC)** – Total expected project cost if current trends continue.
- **Duration at Completion** – Projected total elapsed time from start to finish.

Recommended summary view:

| Metric | Purpose |
|--------|---------|
| Planned vs actual spend | Shows whether cost is tracking to plan |
| Planned vs actual duration | Shows schedule drift clearly |
| Cost per milestone | Helps evaluate where investment is going |
| Scope added after baseline | Explains why budget or duration changed |

If cost or duration moves materially, explain the driver. Common causes are scope growth, under-estimated complexity, quality rework, staffing gaps, and external dependencies. Management does not just need the number; they need the reason and the decision they can make next.

> 💡 **Tip:** Always present cost and duration together. A team can appear "on budget" right up until a late schedule slip extends the burn.

---

### Final Word

Management reporting isn't about ticking boxes. It’s about maintaining visibility, enabling smart decisions, and catching issues early — before they derail timelines or blow budgets.

Keep it:

- **Focused** – Stick to what matters.
- **Honest** – Don’t sugar-coat or hide behind averages.
- **Regular:** Agree a cadence that matches decision cycles and delivery risk; escalate material changes promptly between reports.

### Interpreting the numbers

Define each measure, its source, period and owner before sharing it. Show changes to scope or classification alongside trends so that readers can distinguish a real shift from a change in measurement. Avoid comparing story points or velocity across teams: their estimates and work are not necessarily comparable.

Use reports to support conversation and decisions, not to rank individuals. Summarise only the information the audience needs, protect sensitive detail, and record the decision, owner and follow-up for material risks or variances.