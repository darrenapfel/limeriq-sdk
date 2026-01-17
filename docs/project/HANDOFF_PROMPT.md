# Handoff Prompt: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Before You Start Building

### 1. Read Prerequisites and Confirm Setup

**CRITICAL**: Read [PREREQS.md](./PREREQS.md) and confirm all prerequisites are ready before starting any implementation.

```bash
# Run prerequisite verification
bash scripts/verify-prereqs.sh

# Or manually verify:
node --version          # Must be 22.5+
limeriq --version       # Must be installed
npm --version           # Must be available
```

**Do not proceed** if any prerequisite is blocked or missing.

### 2. Understand Test Requirements

**E2E testing is REQUIRED** unless explicitly skipped in [TEST_PLAN.md](./TEST_PLAN.md).

| Requirement | Details |
|-------------|---------|
| E2E Default | REQUIRED for all user-facing features |
| E2E Commands | `npm run test:e2e` / `npx playwright test` |
| Skip Process | Document in TEST_PLAN.md "E2E Skip Justification" |

See TEST_PLAN.md "Test Policy" section for full E2E requirements.

---

## Handoff Reading Order

### Required (Read First)

1. **[PREREQS.md](./PREREQS.md)** - Verify environment setup
2. **[FOUNDATION_PACKET.md](./FOUNDATION_PACKET.md)** - Executive summary and handoff index
3. **[PRD.md](./PRD.md)** - Product requirements, goals, scope
4. **[USER_STORIES.md](./USER_STORIES.md)** - 15 prioritized user stories
5. **[ACCEPTANCE_TESTS.md](./ACCEPTANCE_TESTS.md)** - 21 acceptance tests

### Reference (As Needed)

- **[TEST_PLAN.md](./TEST_PLAN.md)** - 137 test cases, test policy
- **[ARCHITECTURE.md](./ARCHITECTURE.md)** - Component design, data flow
- **[HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md)** - API contract
- **[SDK_VS_CORE_MATRIX.md](./SDK_VS_CORE_MATRIX.md)** - Feature classification
- **[SECURITY_POLICY.md](./SECURITY_POLICY.md)** - Approval strategy
- **[DECISIONS.md](./DECISIONS.md)** - Decision log

---

## Quick Start Checklist

- [ ] Prerequisites verified (PREREQS.md)
- [ ] Foundation packet read (FOUNDATION_PACKET.md)
- [ ] PRD understood (PRD.md)
- [ ] User stories reviewed (USER_STORIES.md)
- [ ] Acceptance tests identified (ACCEPTANCE_TESTS.md)
- [ ] E2E test requirements understood (TEST_PLAN.md Test Policy)
- [ ] API contract reviewed (HARNESS_API_CONTRACT.md)

---

## Key Decisions to Follow

| Decision | Requirement |
|----------|-------------|
| DEC-011 | E2E testing required by default |
| DEC-012 | Prerequisites must be ready before build |
| DEC-001 | SDK-only MVP (zero core changes) |
| DEC-003 | In-memory session persistence for MVP |
| DEC-006 | Security integrated from Phase 2 |

---

## Build Commands

```bash
# Always use this after changes
npm run build:install

# Run tests
npm run test:unit
npm run test:integration
npm run test:e2e

# Run all tests
npm test
```

---

## Critical Constraints

1. **StreamProtocol is FROZEN** - Do not modify
2. **CLI prompts via stdin** - Not command args
3. **Zero runtime deps** - Node core only for MVP
4. **Node 22.5+ required** - For built-in SQLite

---

## Contact for Questions

If blocked or unclear on requirements, consult:
- DECISIONS.md for past decisions
- PLAN_GAPS.md for known gaps
- Ideas backlog for deferred items

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Pre-Handoff Audit | Initial creation |
