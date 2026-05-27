# Discovery Question Bank

Ask only the questions needed for the current phase. Prefer one question at a time unless the user asks for a questionnaire.

## Product

- What is the system called?
- Who are the primary users?
- What problem does it solve?
- Is it internal-only, public, enterprise, open source, or customer-facing?
- What is the first workflow that must work end to end?
- What must the system explicitly not do?

## Scope

- What should V1 prove?
- What can wait until V2 or V3?
- What is the acceptable depth for V1: prototype, internal MVP, production MVP, or enterprise-ready?
- Are all roles needed in V1?
- Which workflows must be complete rather than shallow?

## Users and Permissions

- What roles exist?
- Can one user have multiple roles?
- What data can each role read, create, update, delete, approve, export?
- Are there tenant or organization boundaries?
- Are there delegated or scoped permissions?

## Data

- What are the core business objects?
- Which objects are sensitive?
- Which objects require audit?
- Which objects require versioning?
- Which objects require soft delete or retention?
- Are there external identifiers or public-facing codes?

## Integrations

- Which external systems are involved?
- Are integrations official, partner-based, user-authorized, or experimental?
- Do external systems require credentials?
- Do actions need human confirmation?
- What happens when external systems fail?

## AI and Automation

- Does AI generate drafts, decisions, or actions?
- What data enters model context?
- What must never enter model context?
- Which outputs require human review?
- Are model costs or credits tracked?
- Are there forbidden actions?

## Security and Privacy

- What personal or sensitive data is processed?
- Is consent required?
- Is data export or deletion required?
- Are logs append-only?
- Are secrets, credentials, or tokens involved?
- Does data cross organization, region, or provider boundaries?

## Delivery

- Preferred stack?
- Existing repository or blank project?
- Deployment target?
- Need mobile, web, API, worker, or CLI?
- Need monorepo?
- Need tests before implementation?
- Need generated docs only, or code artifacts too?
