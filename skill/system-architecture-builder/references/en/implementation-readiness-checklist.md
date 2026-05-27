# Implementation Readiness Checklist

Run this before writing production code.

## Required Architecture Artifacts

- [ ] Project brief exists and is current.
- [ ] PRD or scope document exists.
- [ ] Roles and permissions are explicit.
- [ ] V1 scope and non-goals are explicit.
- [ ] Core workflows are defined.
- [ ] Key state machines are defined.
- [ ] Data model blueprint exists.
- [ ] Database schema strategy is clear.
- [ ] API contract exists or is intentionally deferred.
- [ ] AI/automation spec exists if AI or automation is involved.
- [ ] Privacy/security/risk document exists if sensitive data or external systems are involved.
- [ ] Open questions are listed with downstream impact.

## Implementation Entry Criteria

- [ ] The user approved the architecture direction.
- [ ] The first build slice is identified.
- [ ] The stack is chosen or stack decision is explicitly deferred.
- [ ] The repository structure is known.
- [ ] Dependency policy is known.
- [ ] Verification strategy is known.
- [ ] Secrets and environment handling are known.
- [ ] Data migration policy is known.

## Follow-Up Steps to Output After Readiness

When readiness passes, produce a detailed next-step reminder:

1. Repository and workspace setup
   - create or confirm monorepo/app layout
   - create package manager config
   - create TypeScript/build config
   - create lint/format config

2. Dependency setup
   - list required runtime dependencies
   - list development dependencies
   - request approval before installation if required

3. Database setup
   - validate schema
   - create migration plan
   - create seed policy, if needed
   - define local database environment

4. Shared contracts
   - generate or write schema contracts
   - run typecheck
   - check DTOs do not expose sensitive fields

5. Backend services
   - implement auth context
   - implement RBAC/scope guards
   - implement service layer by module
   - implement audit and logging
   - implement file handling

6. AI / automation workers
   - implement orchestration shell
   - implement context builder
   - implement model/tool adapters
   - implement output validation
   - implement human review flow

7. Frontend surfaces
   - implement role routing
   - implement core workflow screens
   - implement loading/error/empty states
   - implement admin and audit views

8. Testing strategy
   - unit tests
   - contract tests
   - integration tests
   - permission tests
   - workflow tests
   - security and sensitive data tests

9. Deployment preparation
   - environment variables
   - secrets
   - database provisioning
   - storage provisioning
   - background jobs
   - domain and access control

10. Observability
    - application logs
    - audit logs
    - error tracking
    - usage metrics
    - cost metrics

11. Security and privacy review
    - role access
    - sensitive data
    - secrets
    - export/download audit
    - deletion and retention

12. Release readiness
    - smoke tests
    - backup plan
    - rollback plan
    - user onboarding
    - support runbook
