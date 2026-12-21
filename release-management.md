---
---

# Release Management

Release management turns a finished change into a controlled delivery. It makes readiness, responsibility, deployment, and recovery explicit so that the team can balance delivery speed with the risks of change. The pillar covers five connected areas:

- **Quality Bar**
- **Automated Release Process**
- **Staging and Production Environments**
- **Release Authorization**
- **Version Control**

---

## Quality Bar

The **Quality Bar** defines what “ready to release” actually means. It provides a clear, objective threshold for when software is stable enough to ship — balancing quality with time-to-market.

Your bar should be high, but realistic. Typical criteria include:

- Remaining open tasks
- Open bug count and severity
- Percentage of features tested
- Percentage of features documented

Agree on the bar before the release, and record both the evidence and any exceptions. Counts and percentages are signals, not proof of readiness: consider the severity of open issues, the scope actually tested, operational monitoring, support readiness, and the consequences of failure. Name the person who can accept residual risk or postpone the release.


Each feature/task progresses through tracked phases to ensure nothing is missed.

### Task Lifecycle

- **New** – Proposed and awaiting triage or assignment
- **In Development** – Actively being built; iterated until code complete
- **In Test** – Undergoes validation, regression, and coverage checks (see [Testing & QA]({% link testing-qa.md %}))
- **In Documentation** – Features documented and docs tested for clarity and completeness
- **Closed** – Task fully delivered; ongoing bug fixes tracked separately

### Quality Bar Metrics

- ✅ **All tasks closed** – No active development pending
- 🐞 **No open Sev 1 / Pri 1 bugs** – Showstoppers are resolved or blocked
- 🚩 **Punting** – Deliberate deferral of tasks that no longer meet release scope or timing
- 👥 **Triage Team sign-off** – Final approval from the cross-functional release authority

This gives you a shared, unambiguous definition of “done” at release scale.

---

## Automated Release Process

Automate repeatable steps from build to release where practical. Automation reduces repetitive work and can make the process more consistent, but it still needs maintenance, access controls, and a human decision when risk or policy requires one.

Automation should include:

- Build pipelines (CI/CD)
- Automated tests (unit, integration, regression)
- Packaging and deployment scripts
- Environment validation checks

Aim for a repeatable, observable process with clear ownership and a tested recovery path.

---

## Staging and Production Environments

You ship with confidence when your testing environment mirrors the real world. That’s why the Released Method separates:

- **Staging** – Mirrors production as closely as possible; used for final validation
- **Production** – The live, customer-facing environment

Staging is an important check, not a guarantee. Document differences from production, protect test data, and plan production monitoring and rollback or mitigation for problems that staging cannot reveal.

For a live product, distinguish the reviewed change, the qualified artifact, the verified deployment and user acceptance. The [live-product playbook](operating-live-products.md#deliver-a-small-change-with-evidence) includes a release receipt and checks for site-specific behaviour.

---

## Release Authorization

Shipping software is a team sport. **Release authorization** is a structured process led by the Triage Team, which includes engineering, QA, product, and sometimes support or marketing.

- Any member can veto a release based on serious concerns
- Final go/no-go is based on agreed Quality Bar metrics
- Releasing is a decision — not a default

This ensures accountability without bureaucracy.

---

## Version Control

Version control underpins all of this. It’s more than just source history — it’s the foundation for traceability, rollback, and collaboration.

Your version control strategy should:

- Support parallel development (branching model)
- Tie changes to tasks and bugs (issue tracking integration)
- Maintain clean release tags and history
- Be accessible to all team members, including QA and support

Git is the standard. Use it well.

---

## Releasing agent-assisted changes

Agent-generated changes follow the same readiness and recovery controls as any other change. The principal or designated reviewer examines the versioned diff, test and documentation evidence, unresolved risks and deployment plan before approval. Symphony describes deployment through standard GitHub or Azure DevOps pipelines with observability; keep production permissions limited and retain a human release decision. See [Agentic development and Symphony](agentic-development.md).

## Final Word

Release management is a continuous discipline rather than a checkpoint at the end. Prepare the team, the product, and the recovery plan throughout development; then use the evidence available to make a deliberate release decision and learn from the outcome.
