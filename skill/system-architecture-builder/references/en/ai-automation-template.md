# AI and Automation Template

# <Project Name> AI / Automation Spec

Use this only when the project includes AI, agents, workflow execution, external platform actions, scraping, browser automation, or automated decisions.

## 1. Document Purpose

State what this spec controls.

## 2. Capability Classification

Separate:

- AI draft generation
- AI analysis
- human-reviewed automation
- internal experimental automation
- official integrations
- forbidden actions

## 3. Orchestration Architecture

Define:

- registry
- run manager
- context builder
- tool layer
- prompt/template registry
- model/router selection
- output validator
- credit/cost meter
- audit logger
- human review flow

## 4. Common Input Envelope

Define task input and trusted backend context.

## 5. Common Output Envelope

Define structured output, risk flags, target object, visibility, and review requirements.

## 6. Agent or Automation Catalog

For each agent/automation:

- purpose
- phase
- trigger
- allowed roles
- permissions
- context inputs
- forbidden context
- output schema
- writes to
- review requirement
- visibility
- cost rules
- audit
- failure handling
- forbidden actions

## 7. Context Builder Rules

Define field minimization, access checks, consent, redaction, and data boundaries.

## 8. Human Review

Define what must be confirmed before becoming a formal business object or external action.

## 9. Failure Handling

Define failures and whether tasks, usage records, audit, refunds, or retries occur.

## 10. Experimental Automation

If internal experiments are allowed:

- feature flags
- manual checkpoints
- rate limits
- kill switch
- action logs
- screenshots or summaries
- credential boundaries

## 11. Forbidden Actions

List irreversible, unsafe, unauthorized, or opaque actions the system must not perform.

## 12. Open Questions

List unresolved automation risk decisions.
