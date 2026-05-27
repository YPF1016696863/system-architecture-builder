# Stack Adaptation Guide

Use this reference to adapt the architecture process to the user's stack.

## Stack-Neutral Defaults

Always decide these before implementation:

- language
- runtime
- frontend framework
- backend framework
- database
- ORM/query layer
- API style
- auth provider
- file storage
- background jobs
- deployment target
- observability
- test framework

## Web SaaS

Typical options:

- Next.js + API routes/server actions
- React + separate backend
- Rails
- Django
- Laravel
- .NET

Architecture emphasis:

- tenant model
- RBAC
- billing, if needed
- audit
- API contracts
- background jobs

## AI Product

Architecture emphasis:

- orchestration layer
- prompt versioning
- model routing
- context builder
- output validation
- cost tracking
- human review
- audit

## Internal Tool

Architecture emphasis:

- fast auth setup
- role access
- admin workflows
- import/export
- audit for sensitive actions
- pragmatic deployment

## Automation Platform

Architecture emphasis:

- job runs
- step logs
- retries
- idempotency
- manual checkpoints
- credentials
- rate limits
- kill switches
- external action audit

## Mobile App

Architecture emphasis:

- backend contract
- offline/cache strategy
- push notification boundaries
- device permissions
- API DTOs
- privacy controls

## Data Platform

Architecture emphasis:

- ingestion
- transformations
- lineage
- access control
- retention
- quality checks
- export rules
- observability

## Monolith vs Modular Monolith vs Microservices

Default to a modular monolith unless scale, team ownership, compliance, or deployment boundaries justify microservices.

Use microservices only when independent deployment, scaling, or ownership is a real requirement.
