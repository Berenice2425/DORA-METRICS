# 1. Adopt trunk-based development

Status: Accepted · Date: 2026-10-14

## Context
Change failure rate is 25% and lead time is several days because features wait on long-lived branches.

## Decision
Merge small changes to main at least daily behind feature flags; every merge runs CI and can deploy.

## Consequences
+ Smaller batches, faster feedback, lower risk per deploy.
- Needs good test coverage and feature-flag hygiene.
