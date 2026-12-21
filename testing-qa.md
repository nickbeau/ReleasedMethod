---
---

# Testing and Quality Assurance

In the Released Method, testing and quality assurance (QA) are part of development from the start, not a final gate. A layered test strategy combines fast feedback with investigation of real user journeys and operational risks. It helps the team find problems early, understand the evidence behind a release decision, and respond when defects escape.

Choose tests according to risk: what could fail, who would be affected, and how quickly would the team notice? No single test or coverage number proves quality. Review results alongside exploratory findings, known limitations, and the ability to monitor and recover after release. Maintain these checks for dependency and platform changes as well as features; see [Software is a journey](software-journey.md) for the continuing stewardship loop.

---

## 🔍 Testing Methodologies

The Released Method applies multiple layers of testing to catch issues early, reduce risk, and improve maintainability.

### ✅ Unit Tests
- **What**: Test individual components, functions, or classes in isolation
- **Why**: Catch bugs early at the smallest level of code
- **How**: Automated, fast, and run continuously in CI pipelines

---

### 🔬 Code Analysis
- **What**: Static analysis tools that scan source code without executing it
- **Why**: Identify syntax issues, bugs, vulnerabilities, and style violations
- **Tools**: ESLint, SonarQube, StyleCop, etc.

---

### 🤖 Automated UI & Integration Tests
- **What**: Simulate real user flows and system-level interactions
- **Why**: Validate end-to-end functionality, catch regressions early
- **When**: Run on each build or deployment

---

### 🧪 Manual Testing
- **What**: Human-driven exploratory and scenario testing
- **Why**: Catch issues automation misses (usability, edge cases, design quirks)
- **When**: Especially valuable before major releases or after new features

---

## 🐛 Bug Reporting and Management

A good bug tracking system enables fast resolution and accountability. Every bug should include:

- **Title** – Short and descriptive
- **ID** – Unique identifier for tracking
- **Description** – What went wrong, steps to reproduce, expected vs actual behaviour
- **Severity & Priority** – Set during triage
- **Repro Steps** – Clear instructions to consistently recreate the issue
- **Labels** – For categorisation and workflow automation
- **Comments** – For status updates and team communication
- **Originator** – Who reported the bug
- **Owner** – Who is currently assigned to fix it

---

## 🧨 Severity Levels

Severity defines how badly the bug impacts the product:

1. **Critical** – System is down, data loss, or security risk
2. **Major** – Key functionality broken, but with a workaround
3. **Minor** – Cosmetic or non-blocking issue

---

## 📌 Priority Levels

Priority defines how urgently the bug should be fixed. Set during triage:

- **P1** – Fix immediately
- **P2** – Fix in next sprint
- **P3** – Low urgency, fix when convenient
- **Deferred** – Logged, but not scheduled

---

## 🩺 Triage Process

Triage is a regular session to assess, prioritise, and assign bugs or feature requests.

- **Actions**: Investigate, Approve, Reject, or Defer
- **Assignment**: Allocated to a developer, tester, or analyst
- **Review Loop**: Continuous reassessment ensures relevance and proper priority

Treat these levels as a starting point, not a universal service-level agreement. Agree on definitions with the team and support stakeholders, taking account of impact, frequency, exposure, and available workarounds. Record the decision and an owner for deferred issues, then revisit them when circumstances change. Security issues may need a private reporting path rather than an ordinary shared bug report.


---

## 🔁 Post-Triage: Fix, Validate, Regress

Once fixed, bugs go through validation and regression checks:

- **Validation** – The originator or QA confirms the bug is resolved
- **Regression Testing** – New tests are added to ensure the issue doesn’t return
- **Closure** – The bug is marked as Closed only after confirmation and coverage

When an issue depends on a role, site or browser session, name the path and environment each check covers. A clean session and synthetic users do not replace testing an upgrade in an existing session or acceptance by the affected role. See the [live-product investigation guide](operating-live-products.md#follow-the-journey-not-the-first-explanation).

---

## 🧠 Why It Matters

Testing and QA provide evidence about behaviour and expose risks before and after release. They can reduce rework and support confidence, but no test suite can prove the absence of defects or guarantee that users will trust the product. Report what was tested, what was not, and any unresolved issues to the people making the release decision.

---

## Testing agent-generated changes

Ask the agent to supply tests and explain what they cover, then review both the implementation and its tests against the acceptance criteria. Add independent boundary, failure and security cases where appropriate; generated code and tests may repeat the same mistaken assumption. Run checks in an appropriate environment, investigate failures and document gaps. A human reviewer decides whether the evidence supports the change. See [Agentic development and Symphony](agentic-development.md).

## Final Word

Testing and QA in the Released Method are disciplined, automated where possible, and reinforced by strong bug triage and feedback loops. It’s a system that scales with your team — and protects your reputation as you ship faster, smarter, and with fewer surprises.
