# Data Model Template

# <Project Name> Data Model

## 1. Document Purpose

State that this is the blueprint before ORM/SQL implementation.

## 2. Modeling Principles

Include:

- primary key strategy
- timestamps
- tenancy
- soft delete
- audit
- ownership
- sensitive fields
- versioning
- external identifiers

## 3. Core Entity Overview

Group entities by module.

## 4. Relationship Overview

Summarize one-to-one, one-to-many, many-to-many, polymorphic, and external relationships.

## 5. Enum Catalog

Define enums and meanings.

## 6. Entity Details

For each entity:

### EntityName

Purpose:

- Business problem solved.

Phase:

- V1a / V1b / V1c / Future.

Key Fields:

- id
- tenant/organization field, if applicable
- ownership fields
- business fields
- status fields
- timestamps
- deletedAt, if applicable

Relationships:

- Related entities and cardinality.

Permissions:

- Role access rules.

Sensitivity:

- NORMAL / SENSITIVE / HIGH_SENSITIVE / HIGH_RISK or project-specific scale.

Audit:

- Actions that must be logged.

Indexes / Constraints:

- Unique constraints.
- Common query indexes.
- Constraints that require raw SQL or application enforcement.

Notes:

- Implementation warnings.

## 7. Data Retention and Deletion

Define deletion, anonymization, restriction, and audit preservation rules.

## 8. V1 Required Models

List implementation priority.

## 9. Reserved Models

List future placeholders and why they exist.

## 10. Open Questions

List schema decisions that need product or technical confirmation.
