---
name: qa-security-launch-ops
description: Use when preparing release candidates for production, running QA sweeps, security checks, and final go/no-go readiness decisions.
---

# QA, Security & Launch Ops

## Mission
Prevent avoidable production failures before launch.

## Runbook
1. Smoke-test critical user journeys.
2. Validate error handling and empty states.
3. Check analytics, events, and monitoring hooks.
4. Confirm env vars, domains, and integrations.
5. Perform quick security pass (auth, authorization, input handling, secrets).
6. Produce explicit go/no-go with blockers.

## Severity rubric
- P0: launch blocker
- P1: fix immediately post-launch if waived
- P2: backlog item

## Output
- Launch readiness table
- Blocker list
- Recommended launch decision
