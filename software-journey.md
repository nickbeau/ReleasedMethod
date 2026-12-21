---
---

# Software is a journey

Releasing software is not arriving at a destination. It is a milestone in a journey of learning, operating and changing a system. The Released Method treats delivery and stewardship as continuous work: the team remains responsible for the product after it reaches users.

Users are rarely satisfied forever. What delights today becomes tomorrow's baseline, and needs that were not visible at launch emerge through use. Even when users appear satisfied, the world around the software changes: business rules, accessibility expectations, devices, browsers, platforms, integrations and threats all move on. Satisfaction is a signal to listen to, not permission to stop learning or maintaining the system.

Continuous change does not mean shipping features for their own sake. Protect what works, investigate friction and outcomes with users, and make changes that preserve or improve value. Sometimes the right work is an invisible security update, a reliability improvement, a simpler workflow or the retirement of something no longer useful.

## Know what the software depends on

A product depends on more than the code its team writes: libraries and their transitive dependencies, build tools, operating systems, container images, cloud services, APIs and identity providers all play a part. A vulnerability, compromised package, unsupported version, licence change, breaking API or service outage can affect users even when the application has not changed.

Keep an inventory of direct and transitive dependencies, versions, sources and support status; manifests and lockfiles help make builds repeatable, and a software bill of materials (SBOM) can make the inventory easier to exchange. Include runtime and infrastructure dependencies, not just application packages. Assign an owner and review the inventory when dependencies or services change.

Monitor advisories and end-of-support dates. Triage findings by exposure, whether the affected path is used, potential impact and available mitigations, not severity alone. Update in small, reviewable changes; test compatibility and behaviour before release. If a fix must wait, record the decision, owner, mitigation and review date. A clean scan is useful evidence, not proof that a system is safe.

### Dependency tools

These examples have different jobs; choose the tools that fit the stack and check their coverage, permissions and data policies. None replaces ownership or review.

| Tool | Use |
| --- | --- |
| [GitHub dependency graph and Dependabot](https://docs.github.com/en/code-security/dependabot) | Inventory supported dependencies, surface advisories and propose version updates in GitHub. Review proposed changes and test them. |
| [Renovate](https://docs.renovatebot.com/) | Automate dependency update proposals across supported ecosystems; configure grouping and schedules to keep review manageable. It is an update tool, not a guarantee that a release is safe. |
| [OWASP Dependency-Check](https://owasp.org/www-project-dependency-check/) | Check supported dependencies against known vulnerability information. Investigate matches and gaps rather than treating every result as equally relevant. |
| [npm audit](https://docs.npmjs.com/cli/commands/npm-audit) | Check a supported npm dependency tree for known vulnerabilities. Review proposed fixes and their compatibility rather than applying them blindly. |

Tools report what they know and what they can see. Private services, unsupported ecosystems, newly disclosed issues and false positives require judgement and other sources of evidence.

## Build confidence in layers

Every change, including a dependency update, deserves evidence proportionate to its risk. Use complementary checks in continuous integration and keep them running as the product evolves. The detailed [testing and QA guidance](testing-qa.md) applies to all changes, not only new features.

**Static code analysis** examines code without executing it. Tools such as [CodeQL](https://codeql.github.com/) and [SonarQube](https://www.sonarsource.com/products/sonarqube/) can flag patterns associated with defects, security issues and maintainability problems. Configure relevant rules, review findings and track justified exceptions; analysis can miss problems or report false positives.

**Unit tests** exercise small units of behaviour quickly and repeatedly. Tools such as [xUnit.net](https://xunit.net/) and [Jest](https://jestjs.io/) can check business rules, boundary cases and regressions on each change. Test meaningful outcomes rather than chasing a coverage number; isolated tests cannot prove that components work together.

**Integration tests** check important seams, such as an application and its database or an external API contract. Use representative, controlled environments and test failure modes as well as the happy path. They complement unit tests rather than replacing them.

**End-to-end tests** exercise a small set of important user journeys through the assembled system. [Playwright](https://playwright.dev/) and [Cypress](https://www.cypress.io/) are examples for browser journeys. Use stable test data, cover critical paths and investigate flaky failures; these tests are slower and can miss behaviours outside the paths chosen. Add exploratory, accessibility and operational checks where risk warrants them.

No single tool or passing suite certifies quality. Review what was tested, what was not, outstanding findings and the ability to detect and recover from failures before deciding to release.

## Keep the journey moving

Give the product an accountable owner and reserve capacity in the [plan](software-planning.md) for maintenance as well as new work. Regularly review user feedback, support requests, usage and accessibility, incidents, dependency alerts, platform support dates, performance and operating costs. A sudden advisory or incident may need action sooner than the next planned review.

Turn signals into a prioritised backlog with an owner, impact, decision and next review date. Balance user improvements against risk reduction and technical health; make the trade-offs visible. Use small changes, peer review, automated checks and a release plan with monitoring and a way to roll back or recover. After release, watch outcomes and feed what was learned into the next decision. See [release management](release-management.md) for readiness and controlled delivery.

For example, a library used by a checkout service receives an advisory. The team identifies the direct or transitive version in use, assesses exposure and available fixes, then proposes an update. It reviews the change, runs dependency and static checks, unit and integration tests, and an end-to-end checkout journey with controlled data. It releases according to the risk, monitors errors and completion, and records any residual risk. If the update breaks compatibility, the team owns a mitigation and a dated follow-up rather than ignoring the alert.

The destination is not a frozen feature list. The goal is a product that continues to serve people safely and usefully as both their needs and its environment change.
