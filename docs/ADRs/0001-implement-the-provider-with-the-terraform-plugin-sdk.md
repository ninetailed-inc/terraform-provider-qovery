# Implement the provider with the Terraform Plugin SDK

- Status: Accepted
- Scope: Qovery Terraform Provider Prototype

## Context

The prototype exposes Qovery concepts through Terraform resources and needs Terraform-compatible schemas and CRUD behavior.

## Decision

Use Go and the Terraform Plugin SDK for the provider implementation.

## Consequences

Provider schema changes must stay aligned with examples and generated resource documentation; the repository is currently inactive.

