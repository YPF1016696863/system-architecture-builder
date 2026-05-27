# Artifact Catalog

Use this reference to choose project artifacts. Do not create every artifact by default.

## Foundation

| Artifact | Purpose | Create When |
| --- | --- | --- |
| `AGENTS.md` | Project-level agent rules and constraints | Always for long-lived coding projects |
| `docs/PROJECT_BRIEF.md` | Stable business and product context | Always for greenfield systems |
| `docs/PRD.md` | Product requirements and scope | Always before implementation |
| `docs/MVP_SCOPE.md` | Narrow release scope | When PRD is large or V1 must be split |
| `docs/ROADMAP.md` | V2/V3 planning | When roadmap affects V1 architecture |

## Architecture

| Artifact | Purpose | Create When |
| --- | --- | --- |
| `docs/ARCHITECTURE.md` | System modules and runtime design | When stack or module boundaries are complex |
| `docs/DATA_MODEL.md` | Entity and relationship blueprint | Before schema generation |
| database schema | ORM/SQL implementation | After data model approval |
| `docs/API_CONTRACT.md` | Backend/frontend contract | Before API handlers |
| shared contracts | Type-level API schemas | After API contract approval |

## AI and Automation

| Artifact | Purpose | Create When |
| --- | --- | --- |
| `docs/AGENT_SPEC.md` | AI agent workflow and boundaries | When AI agents exist |
| `docs/AUTOMATION_SPEC.md` | External or internal automation workflow | When actions are executed by system |
| `docs/EXPERIMENTAL_AUTOMATION_SPEC.md` | Internal high-risk experiments | When validating risky automation |
| prompt templates | Prompt definitions | After agent spec approval |

## Governance

| Artifact | Purpose | Create When |
| --- | --- | --- |
| `docs/PRIVACY_SECURITY.md` | Privacy and security controls | When personal, sensitive, or regulated data exists |
| `docs/RISK_REGISTER.md` | Product, technical, and compliance risks | When risk affects design or rollout |
| `docs/OPERATIONS.md` | Admin, support, runbook | Before real users or production |

## Implementation Planning

| Artifact | Purpose | Create When |
| --- | --- | --- |
| `docs/IMPLEMENTATION_PLAN.md` | Ordered build plan | After readiness gate |
| `docs/TEST_STRATEGY.md` | Test layers and critical flows | Before implementation of risky flows |
| `docs/RELEASE_CHECKLIST.md` | Pre-launch readiness | Before production deployment |
