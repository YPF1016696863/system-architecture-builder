# Workflow

Use this reference when running the full architecture setup process.

## 1. Context Discovery

Goal: understand the project before creating artifacts.

Collect:

- system name
- product category
- target users
- internal vs public usage
- business objective
- deployment assumptions
- existing code or blank project
- preferred stack, if any
- compliance or risk level
- AI, automation, external platform, payment, file, or data processing needs
- expected V1 deadline and depth

Output:

- project summary
- assumptions
- unknowns
- recommended artifact sequence

Gate:

- The user agrees with the project direction and artifact sequence.

## 2. Project Brief

Goal: create the stable context file future agents must read first.

Include:

- product positioning
- target users
- roles
- core workflows
- principles
- system boundaries
- deployment assumptions
- non-goals
- future roadmap

Gate:

- The brief can guide future tasks without the original conversation.

## 3. PRD and Scope

Goal: define user-visible behavior and delivery boundaries.

Include:

- role capabilities
- permission rules
- workflows
- lifecycle/status machines
- V1/V2/V3 scope
- non-goals
- acceptance criteria
- edge cases

Gate:

- A developer can tell what V1 must and must not build.

## 4. Architecture Boundary

Goal: decide the system shape before implementation.

Include:

- application boundaries
- module boundaries
- data boundaries
- integration boundaries
- runtime boundaries
- high-risk boundaries
- stack recommendation or stack adaptation

Gate:

- Major implementation choices are explicit or intentionally deferred.

## 5. Data Model Blueprint

Goal: define schema intent before ORM/SQL.

Include:

- entities
- fields and field types
- relationships
- enums
- tenancy
- ownership and permissions
- audit
- privacy
- retention
- indexes and unique constraints
- soft delete strategy
- V1 required vs future reserved

Gate:

- ORM/SQL generation no longer requires guessing.

## 6. Database Schema

Goal: translate approved blueprint into schema code.

Rules:

- Do not create migrations unless asked.
- Do not seed unless asked.
- Add comments for constraints the ORM cannot express.
- Validate schema if tools exist and dependency installation is not required.

Gate:

- Schema is syntactically plausible and aligned with the data model.

## 7. API Contract

Goal: define backend/frontend boundaries before handlers.

Include:

- auth context
- role and scope rules
- request schemas
- response DTOs
- error format
- pagination
- file handling
- sensitive field exclusions
- audit requirements
- forbidden APIs

Gate:

- API handlers can be implemented without exposing raw database models.

## 8. AI / Automation Spec

Use when the project includes AI, agent workflows, workflow automation, third-party platform actions, scraping, message sending, or external execution.

Include:

- orchestration layer
- context builder
- tools
- model routing
- credit/cost tracking
- output validation
- human review
- failure handling
- forbidden actions
- experimental vs production capabilities

Gate:

- AI or automation cannot directly perform irreversible actions without review.

## 9. Privacy / Security / Risk

Goal: define safety and governance boundaries.

Include:

- data classification
- access boundaries
- consent
- deletion and retention
- audit
- credential handling
- external data handling
- cross-border or third-party processing
- risk register

Gate:

- Sensitive data and high-risk actions have explicit controls.

## 10. Implementation Readiness

Goal: decide if implementation can start.

Run the checklist in `implementation-readiness-checklist.md`.

Output detailed next-step reminders:

- repository setup
- package setup
- workspace structure
- typecheck and lint setup
- database validation
- migration plan
- shared contracts
- backend service sequence
- worker/job sequence
- frontend sequence
- test strategy
- secrets and deployment
- observability
- security review
- release plan

Gate:

- The user explicitly approves entering implementation.
