# Foundation Packet: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Executive Summary

The limerIQ Embedded SDK (`@limeriq/sdk`) enables application developers to run the limerIQ CLI programmatically in CLI tools, Electron apps, and desktop applications. The SDK wraps the existing CLI via stdio transport, exposing a TypeScript API for workflow execution, event streaming, and approval/question callbacks.

**Key Characteristics**:
- **SDK-Only MVP**: No core CLI changes required (StreamProtocol v1.0.0 is frozen)
- **Secure by Default**: All tool executions require explicit approval unless allowlisted
- **Event-Driven**: Callbacks for lifecycle events, approvals, and questions
- **Node.js First**: TypeScript/Node.js 22.5+ with zero runtime dependencies

**Timeline**: 4-6 weeks for MVP (core SDK with security defaults)

**Scope**:
- 15 user stories (7 P0, 6 P1, 2 P2)
- 21 acceptance tests (13 P0, 6 P1, 2 P2)
- 137 total test cases across unit, integration, E2E, security, and UX

**MVP Deliverables**:
1. `@limeriq/sdk` npm package with `LimeriqClient` API
2. Input/output contract (workflow, prompt, options → lifecycle events)
3. Approval and question callback interfaces
4. In-memory session persistence with resume
5. Security defaults (approval required, empty allowlist, opt-in headless)

**Post-MVP**:
- CLI reference app (P1)
- Electron reference app (P1)
- Persistent session storage (IDEAS_BACKLOG #6)
- Harness skill for AI agents

---

## Handoff Index

### Core Planning Documents

| Document | Purpose | Priority |
|----------|---------|----------|
| [PRD.md](./PRD.md) | Product requirements, goals, scope, risks, requirements tables | **Start Here** |
| [USER_STORIES.md](./USER_STORIES.md) | 15 prioritized user stories with acceptance criteria | **Start Here** |
| [ACCEPTANCE_TESTS.md](./ACCEPTANCE_TESTS.md) | 21 acceptance tests mapped to user stories | **Start Here** |
| [TEST_PLAN.md](./TEST_PLAN.md) | 137 test cases: unit, integration, E2E, security, UX | Reference |

### Architecture and Design

| Document | Purpose | Priority |
|----------|---------|----------|
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Component architecture, data flow, NFRs, risk register | Reference |
| [HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md) | SDK input/output contract, event model, callbacks | Reference |
| [SDK_VS_CORE_MATRIX.md](./SDK_VS_CORE_MATRIX.md) | Feature classification: SDK-only vs core changes | Reference |
| [SECURITY_POLICY.md](./SECURITY_POLICY.md) | Approval strategy, allowlists, secure defaults | Reference |
| [DEPENDENCIES.md](./DEPENDENCIES.md) | Internal references, proposed modules, external deps | Reference |

### Project Management

| Document | Purpose | Priority |
|----------|---------|----------|
| [PROJECT_STATE.md](./PROJECT_STATE.md) | Initial state, constraints, assumptions | Reference |
| [PROGRESS.md](./PROGRESS.md) | Milestones, iteration roadmap, sprint planning | Reference |
| [DECISIONS.md](./DECISIONS.md) | Decision log, assumptions, open questions | Reference |
| [FOUNDATION_PACKET.md](./FOUNDATION_PACKET.md) | This document - executive summary and handoff | **Start Here** |

### Prerequisites and Setup

| Document | Purpose | Priority |
|----------|---------|----------|
| [PREREQS.md](./PREREQS.md) | Required services, secrets, dev prerequisites, verification steps | **Read First** |
| [HANDOFF_PROMPT.md](./HANDOFF_PROMPT.md) | Builder instructions with prereq and E2E requirements | **Read First** |

### Supporting Documents

| Document | Purpose | Priority |
|----------|---------|----------|
| [IDEAS_BACKLOG.md](./IDEAS_BACKLOG.md) | 18 optional/future enhancement ideas | Optional |
| [MARKET_RESEARCH.md](./MARKET_RESEARCH.md) | Competitive analysis and market positioning | Optional |
| [PLAN_GAPS.md](./PLAN_GAPS.md) | Gap analysis with recommendations | Optional |

---

## Quick Start for Builder

### Project Type

**Existing codebase** with new SDK package. The CLI and StreamProtocol are mature. The SDK is greenfield code with well-defined interfaces.

### Key Files to Reference

1. **Protocol types**: `src/core/streaming/StreamProtocol.ts` (FROZEN)
2. **Reference implementation**: `src/extension/OrchestratorClient.ts`
3. **Stdio transport**: `src/cli/transport/StdioClientTransport.ts`
4. **CLI entry**: `src/cli/orchestrator-cli.ts`

### First Steps

1. **Read PREREQS.md** and verify all prerequisites are ready
2. Read PRD.md for requirements and scope
3. Read ACCEPTANCE_TESTS.md for P0 test definitions
4. Create `packages/sdk/` directory structure
5. Implement LimeriqClient with binary locator
6. Run P0 acceptance tests as you implement

### Test Policy Summary

**E2E tests are REQUIRED by default** unless explicitly opted out in TEST_PLAN.md.

| Policy | Requirement |
|--------|-------------|
| E2E Default | REQUIRED for all user-facing features |
| E2E Commands | `npm run test:e2e` / `npx playwright test` |
| Skip Justification | Must be documented in TEST_PLAN.md |

See TEST_PLAN.md "Test Policy" section for full details.

### Build Commands

```bash
# After changes to SDK
npm run build:install    # Always use this, not just compile

# Run tests
cd packages/sdk && npm test
```

### Critical Constraints

1. **StreamProtocol is FROZEN** - Do not modify `src/core/streaming/StreamProtocol.ts`
2. **CLI prompts via stdin** - Use stdin, not command args
3. **Zero runtime deps** - MVP uses only Node core modules
4. **Node 22.5+ required** - For built-in SQLite (future)

---

## Handoff Checklist

- [x] PRD with requirements and risks
- [x] User stories with acceptance criteria
- [x] Acceptance tests with traceability
- [x] Comprehensive test plan (137 cases)
- [x] Test policy with E2E requirements
- [x] Architecture with component design
- [x] API contract with event model
- [x] SDK vs core classification matrix
- [x] Security policy with defaults
- [x] Dependencies inventory
- [x] Project state documentation
- [x] Progress/milestone tracking
- [x] Decision log with reconciliation
- [x] Prerequisites documentation (PREREQS.md)
- [x] Handoff prompt for builders (HANDOFF_PROMPT.md)
- [x] Foundation packet (this document)

**Plan Status**: Complete and ready for implementation.

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Plan Review Synthesis | Initial creation |
| 2026-01-16 | 1.0.1 | Pre-Handoff Audit | Added PREREQS.md, HANDOFF_PROMPT.md, test policy references |
