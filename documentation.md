---
---

# Documentation

Documentation helps people understand, use, operate, and change software. It is most useful when it answers a real reader's question and stays close to the work it describes. This chapter outlines the documents a team may need throughout a project; choose the depth and format to suit the audience and risk.

Assign an owner, identify the intended audience, and review documentation when the product or process changes. Record decisions and their rationale, not just the current state. Test important instructions with someone who did not write them, and retire or label material that is no longer current.

---

## 1. Envisioning

Start with clarity. Envisioning is about boiling down ambition into simple, powerful statements that everyone on the team can rally around. These should be easy to remember, easy to repeat, and laser-focused on the end-user benefit.

Examples:

> "Enable seamless international travel through a secure, verifiable COVID-19 vaccine passport."
> "Help accountants reduce costs and delight clients with smart document automation."

An effective vision is short, sharp, and motivating. If it doesn’t fit on a slide or get you excited, rewrite it.

---

## 2. Architecture

Architecture documentation explains the system's important structures and decisions. Describe the technology, integrations, and principles at a level useful to the people building and operating it. Include the constraints and assumptions behind decisions, and revisit them as the product evolves:

- Technology choices and rationale
- Core components and how they interact
- Integration points and boundaries
- Key design decisions and trade-offs

---

## 3. Developer Documentation

This is your dev team's bible. It should make it dead simple for internal and external developers to understand how things work, how to contribute, and how to stay aligned with standards.

Include:

- Coding conventions and code structure
- Branching strategy and pull request process
- CI/CD pipelines
- Deployment process and environments
- Testing frameworks and coverage expectations

Clear, maintained developer documentation helps people contribute and reduces avoidable rework.

---

## 4. SDKs

If external devs are building on top of your product, a polished SDK is non-negotiable. This isn’t just some API reference dump — make it easy for others to succeed.

An effective SDK should have:

- Well-documented APIs with examples
- Client libraries for common languages
- Authentication and usage instructions
- Sandbox/test environments
- Sample apps and “hello world” demos

The goal is zero-friction adoption.

---

## 5. Implementation Documentation

Think like a sysadmin. This documentation covers everything needed to install, configure, run, and troubleshoot your software in a real-world environment.

Include:

- Installation guides (automated and manual)
- Configuration options and templates
- Environment variables and secrets handling
- Common issues and how to fix them
- Upgrade/downgrade instructions

Make it so clear that even a junior tech can follow it.

---

## 6. Platforms & Release Management

Track what you support, how you roll out changes, and what users can expect. Clear release documentation reduces support tickets and keeps customers happy.

Cover:

- Supported platforms (OS, browsers, hardware)
- Versioning policy (e.g. SemVer)
- Release notes (features, bug fixes, breaking changes)
- Rollout evidence by environment, what remains unverified, and the next owner or decision (see the [release receipt](operating-live-products.md#verify-communicate-and-keep-a-way-back))
- Update/rollback instructions
- EOL (end-of-life) policies

---

## 7. Documentation Quality Control

Docs go stale — fast. Set up a regular review cadence and assign ownership. Spelling mistakes and outdated steps kill trust.

Quality control includes:

- Peer reviews and style guides
- Doc versioning and change tracking
- Feedback loops from devs and users
- Automated link and code snippet testing
- Clear ownership for each section

---

## Final Word

Treat documentation as part of delivery, with the same attention to review and maintenance as the product itself. Clear, current guidance helps users and colleagues act with confidence.
