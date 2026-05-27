# API Contract Template

# <Project Name> API Contract

## 1. Document Purpose

Explain that this guides shared contracts, API handlers, and frontend calls.

## 2. API Principles

Include:

- API style
- authentication
- tenant scope
- RBAC
- DTO over raw database models
- sensitive field exclusions
- audit
- idempotency, if needed
- versioning, if needed

## 3. Auth Context

Define request context fields.

## 4. Common Response Format

Define success, list, and error response wrappers.

## 5. Error Codes

Define stable error codes and when to use them.

## 6. Pagination, Sorting, Filtering

Define standard query shapes.

## 7. RBAC and Scope Rules

Define access rules by role and object.

## 8. Audit Requirements

List API categories that must write audit records.

## 9. API Module Overview

List modules and V1 phase.

## 10. Endpoint Details

For each endpoint:

- Method
- Path
- Purpose
- Roles allowed
- Scope rules
- Request body/query
- Response DTO
- Audit requirement
- Sensitive data notes
- Phase
- Notes

## 11. File APIs

If files exist, define upload request, completion, download URL, access log, export behavior.

## 12. AI / Automation APIs

If applicable, define trigger APIs, review APIs, context boundaries, and forbidden APIs.

## 13. Non-Goals and Forbidden APIs

List APIs that must not exist.

## 14. V1 Required API List

List endpoints required for the first build.

## 15. Open Questions

List API decisions that need confirmation before shared contracts or handlers.
