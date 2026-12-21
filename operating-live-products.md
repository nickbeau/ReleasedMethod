---
nav_key: pillars
---

# Operating and modernising a live product

A live product is not a greenfield build. People already depend on its URLs, permissions, exports and workarounds. Some of that behaviour is deliberate and some is accidental. Before changing it, agree on what must hold, what can change and what nobody has proved yet.

Use the two playbooks below together or independently. The first gets a specific change into service safely. The second establishes whether replacement reporting is fit for its intended users.

## Deliver a small change with evidence

### Establish the baseline

Record the running version and configuration differences for each target site, the affected user journey, the previous known-good version and how to recover it. Work from what's deployed, not just the default branch. Compare the proposed release against the version actually running; another merged change may otherwise be promoted without anyone deciding to ship it.

Keep independent changes independently reviewable where practical. A browser asset fix, a wording change and a reporting redesign may share a screen but have different risks. If they must ship together, name them in the release decision, verify the combined version and explain what can be rolled back independently.

### Follow the journey, not the first explanation

For a user who signs in and lands on the wrong page, first capture the site, role, approximate time with time zone, expected destination, actual destination and whether the browser session was new or already open. Ask for the minimum needed; don't ask for a password, session token, personal records or an unredacted network capture.

Trace the intended path from link to sign-in, any role-selection step, and the final screen. Check the relevant server, identity and edge records where available. If the logs do not cover the attempt, say so. A later success doesn't establish why an earlier attempt failed.

Test an existing browser session as well as a clean one after an upgrade. For static assets that need to be refreshed when they change, use a content fingerprint or a release-scoped identity and verify that the returned assets match the deployed page. Keep personalised pages and sign-in responses under their intended cache policies. A cached asset can explain stale presentation; it does not, by itself, explain a lost login session or a broken return path.

### Keep the gates separate

| Gate | Evidence | What it does not prove |
| --- | --- | --- |
| Reviewed change | Expected diff against the deployed baseline, tests run on the reviewed revision, review findings closed or explicitly accepted | The merged revision was packaged or deployed |
| Qualified release | Tests on the exact release revision; package identifiers or digests; which required, advisory and skipped checks ran | An environment is serving the package |
| Staging deployment | Confirm each intended site is serving the expected release; record health, representative journey checks and the recovery point | A real user's role sees the right data |
| User acceptance | An authorised representative completes the agreed workflow with expected records and totals | Permission to promote to production |
| Production release | Named approver, exact scope and version, release window, recovery trigger and monitored post-release checks | Every user or workflow was tested |

Keep build/test automation separate from permission to deploy. Promote a known artifact, not a moving alias, and check what a release tag or publication actually triggers before using it. If a check was skipped, report it as skipped and obtain the missing evidence or a decision from the appropriate risk owner. A lack of data is not a passed check.

### Verify, communicate and keep a way back

Verify each site separately. A sign-in redirect that preserves the intended destination is useful evidence, but it is not an authenticated reporting smoke test. Use approved test accounts for the minimum checks that need authentication. Record any unsafe rollback assumption, such as old code being unable to read the upgraded schema; in that case agree on a tested forward recovery or restore path.

| Release receipt | Record |
| --- | --- |
| Scope | What changed, affected sites, what stayed unchanged |
| Identity | Previous and new version, tested revision, artifact identifier |
| Verification | Checks run or skipped, observed result per site, time and evidence link |
| Acceptance | Named decision owner, roles and workflows still to verify |
| Recovery | Trigger, approver, reversible action and check after recovery |

For a status update, say **merged**, **deployed**, **verified** or **accepted**, and add the environment. Example: “Deployed to staging; both sites serve the expected build. Sign-in routing passed. Finance has not yet confirmed report totals, so production is on hold.” Give users a focused retest and ask only for the evidence needed to investigate a failure.

## Replace reporting without changing its meaning

### Inventory what people rely on

Give every report or export a stable identifier. For each one, record why someone uses it, its owner, eligible roles and scope, visible columns, export fields, filters, default dates, calendar and time zone, totals, row limits, audit needs, and the source of the legacy evidence. Note where source material is missing or inconsistent. Do not use “parity” to describe a report you have not reconciled.

Agree whether you are preserving, intentionally changing, replacing or retiring each item. Treat screen and export decisions separately. For example, omitting a column from a view does not necessarily mean it is approved for export, and an export may need separate audit or size controls.

### Test meaning and access before polish

Keep navigation, labels and charts separate from decisions about the data unless the product owner explicitly approves both. Give readers exact values in a table as well as chart summaries. Test search, filters, empty states, keyboard use and narrow screens. Confirm the chart, table and export use the intended filters and agree where they claim to represent the same data; explain any deliberate differences.

Verify access at the server as well as in navigation. Use synthetic fixtures with separate organisations, with users permitted and not permitted to view a report, and with scoped records the product should and should not return. Include date boundaries, aggregation, pagination, no-data cases, and display versus export. Also verify an authorised real role in the target environment without impersonating a user or collecting customer records into test evidence.

### Write down what the owner is deciding

Use one entry for each unresolved question. Reuse a prior decision when it still applies; don't ask the owner to approve it again just because the interface changed.

| Decision | Current behaviour and evidence | Options and recommendation | Impact and validation | Owner and state |
| --- | --- | --- | --- | --- |
| Example: monthly report cut-off | New report uses calendar months; former year-end handling is unverified | Keep calendar months for this release; defer claiming historical equivalence | Confirm a month-end sample and state the reporting period visibly | Reporting owner; pending |

Keep this decision list separate from acceptance and operational readiness. Product approval settles definitions and scope; user acceptance demonstrates that the agreed workflows work; release authorization decides when the verified change can go live. One does not substitute for another.

## Start with one journey

Pick one report and one affected role. Write the expected result and collect one trusted comparison. Test it on a known version with synthetic data, then have an authorised representative validate the intended role and scope. Only broaden the rollout once you can say what the evidence proves and what remains open.

Related: [Release management](release-management.md), [Testing and QA](testing-qa.md), [Management reporting](management-reporting.md) and [Agentic development and Symphony](agentic-development.md).
