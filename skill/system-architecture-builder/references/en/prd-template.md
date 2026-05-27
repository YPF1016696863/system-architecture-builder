# PRD Template

# <Project Name> PRD

## 1. Document Purpose

Explain what this PRD governs and what artifacts depend on it.

## 2. Product Goals

- business goals
- user goals
- operational goals
- non-goals

## 3. Users and Roles

Define roles, capabilities, restrictions, and visibility.

## 4. Permission Matrix

Use a table:

| Object | Role | Create | Read | Update | Delete | Approve | Export | Constraints |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |

## 5. Core User Journeys

For each journey:

- actor
- preconditions
- steps
- success outcome
- failure states

## 6. Lifecycle and State Machines

For each important object:

- enum values
- allowed transitions
- actor allowed
- audit required
- rollback allowed

## 7. V1 Scope

Split if needed:

- V1a: core loop
- V1b: enhancements
- V1c: management/governance

## 8. V1 Non-Goals

Explicitly list features not to build.

## 9. Module Requirements

For each module:

- purpose
- roles
- key objects
- primary actions
- validations
- audit
- acceptance criteria

## 10. AI / Automation Requirements

If applicable:

- AI capabilities
- human review
- forbidden actions
- task logging
- cost tracking

## 11. Privacy and Security Requirements

Summarize data sensitivity, access control, audit, deletion, export, and credential handling.

## 12. Acceptance Criteria

Use Given / When / Then.

## 13. Open Questions

List unresolved product decisions and downstream impact.
