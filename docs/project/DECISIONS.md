# Decisions: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Decision Log

### DEC-001: SDK-Only MVP Approach

**Decision**: MVP will be implemented entirely in SDK wrapper with ZERO core CLI changes.

**Rationale**:
- StreamProtocol v1.0.0 provides all required message types (audit complete)
- CLI already supports all needed flags (`--stdio`, `--session-id`, `--model`, etc.)
- Lower risk: no production CLI changes required
- Faster delivery: no cross-team coordination needed

**Alternatives Considered**:
1. **Core + SDK**: Add new protocol messages for better handshake → Rejected (protocol frozen, adds risk)
2. **CLI fork**: Create SDK-specific CLI variant → Rejected (maintenance burden, fragmentation)

**Status**: Approved

---

### DEC-002: Reference Apps as P1 (Post-MVP)

**Decision**: Reference CLI and Electron apps are classified as P1, not MVP-blocking.

**Rationale**:
- PRD mentioned reference apps in MVP slice, but USER_STORIES correctly classified them as P1
- MVP should focus on core SDK functionality
- Apps can ship shortly after SDK without blocking initial release

**Conflict Resolved**: PRD vs USER_STORIES priority mismatch. USER_STORIES classification retained.

**Status**: Approved

---

### DEC-003: Session Persistence - In-Memory for MVP

**Decision**: MVP session persistence is IN-MEMORY only. Persistent storage (SQLite) is post-MVP.

**Rationale**:
- "Minimal session persistence" in PRD was ambiguous
- In-memory persistence covers session resume within process lifetime
- Full persistence (across app restarts) requires SQLite, which adds complexity
- IDEAS_BACKLOG #6 tracks persistent sessions as enhancement

**Scope Clarification**:
- MVP: Resume within same process (in-memory buffer)
- Post-MVP: Resume across restarts (SQLite persistence)

**Status**: Approved

---

### DEC-004: Allowlist Format - Tool Names with Optional Globs

**Decision**: Allowlist supports exact tool names and glob patterns. Path allowlists are separate.

**Format**:
```typescript
allowlist: ['Read', 'Glob', 'mcp__*']        // Tool allowlist
allowedPaths: ['./src/**', '!**/.env*']      // Path allowlist
```

**Rationale**:
- Simple exact match covers 80% of use cases
- Glob patterns enable advanced configurations
- Separate path allowlist keeps concerns clear
- Matches existing CLI permission patterns

**Status**: Approved

---

### DEC-005: Approval Timeout Behavior

**Decision**: Approval timeout defaults to undefined (wait indefinitely). When set, timeout triggers denial.

**Rationale**:
- Indefinite wait is safest for interactive applications
- Explicit timeout enables automation scenarios
- Denial on timeout is fail-closed (secure)

**Status**: Approved

---

### DEC-006: Phase Sequencing - Security Integrated Throughout

**Decision**: Security implementation starts in Phase 2 (SDK Wrapper), not delayed to Phase 5.

**Rationale**:
- Opus review flagged Security as Phase 5 being too late
- Security defaults should be built-in from start, not bolted on
- Phase 5 becomes "security hardening and audit" rather than initial implementation

**Original**: Security in Phase 5 only
**Revised**: Security basics in Phase 2, hardening in Phase 5

**Status**: Approved

---

### DEC-007: Checkpoint Semantics for Session Resume

**Decision**: A checkpoint is created after each step completion. Resume continues from last completed step.

**Rationale**:
- Step boundaries are natural checkpoints
- Mid-step resume is complex and error-prone
- Matches existing CLI session behavior

**Clarification**: US-006 "checkpoint" now defined as step completion boundary.

**Status**: Approved

---

### DEC-008: Input Validation Requirement (SEC-008)

**Decision**: Add SEC-008 for explicit input validation before CLI spawn.

**Rationale**:
- GPT review identified missing input validation requirement
- Prompt injection defense requires input sanitization
- Fail-fast on invalid inputs improves UX

**Added**: SEC-008 in SECURITY_POLICY.md

**Status**: Approved

---

### DEC-009: Component Naming Standardization

**Decision**: Use ARCHITECTURE.md component names as canonical across all documents.

**Canonical Names**:
| Canonical | Aliases (deprecated) |
|-----------|---------------------|
| LimeriqClient | SDK client |
| Event Router | EventRouter, Event System |
| Approval Policy Manager | ApprovalPolicy, Security Defaults |
| Binary Locator | BinaryLocator |
| Session Manager | SessionManager |
| Stdio Transport | StdioTransport |

**Status**: Approved

---

### DEC-010: External Dependency Decisions

**Decision**: MVP uses ZERO external runtime dependencies. Optional deps are deferred.

| Dependency | Decision | Rationale |
|------------|----------|-----------|
| `minimatch` | Defer | Use `micromatch` patterns in Node glob |
| `dotenv` | Defer | Host app handles env loading |
| `uuid` | Reject | Use `crypto.randomUUID()` (built-in) |

**Status**: Approved

---

### DEC-011: E2E Testing Required by Default

**Decision**: E2E tests are REQUIRED by default for all user-facing features unless explicitly opted out.

**Rationale**:
- E2E tests catch integration issues that unit/integration tests miss
- SDK depends on CLI subprocess which requires real E2E validation
- Approval/question flows are user-facing and critical to test end-to-end
- Skipping E2E must be a deliberate, documented decision

**Opt-Out Process**:
1. Document skip reason in TEST_PLAN.md "E2E Skip Justification" table
2. Get approval from project lead
3. Add compensating tests (more integration coverage)

**Status**: Approved

---

### DEC-012: Prerequisites Must Be Ready Before Build

**Decision**: All prerequisites in PREREQS.md must be verified before starting the build workflow.

**Rationale**:
- Prevents wasted effort from missing dependencies
- CLI binary availability is critical for all SDK functionality
- Node.js version affects built-in module availability
- Early verification catches environment issues

**Verification**:
- Run `bash scripts/verify-prereqs.sh` before starting implementation
- CI workflow includes prereq verification step
- Build workflow blocks if prereqs not satisfied

**Status**: Approved

---

## Assumptions Register

### Validated Assumptions

| ID | Assumption | Validation | Date |
|----|------------|------------|------|
| A-001 | StreamProtocol has approval-request message | Confirmed in protocol audit | 2026-01-16 |
| A-002 | StreamProtocol has question-request message | Confirmed in protocol audit | 2026-01-16 |
| A-003 | CLI supports --stdio mode | Confirmed in CLI args | 2026-01-16 |
| A-004 | CLI supports --session-id flag | Confirmed in CLI args | 2026-01-16 |
| A-005 | All 32 features can be SDK-only | Validated in SDK_VS_CORE_MATRIX.md | 2026-01-16 |

### Unvalidated Assumptions

| ID | Assumption | Risk if False | Verification Plan |
|----|------------|---------------|-------------------|
| A-101 | CLI --version returns parseable semver | Low | Test in binary locator |
| A-102 | Stdio JSON framing consistent on Windows | Medium | Cross-platform CI matrix |
| A-103 | Session resume replays all pending events | Medium | Integration test |
| A-104 | Large prompts work via stdin (100KB+) | Low | Stress test |

---

## Open Questions

### Resolved

| Question | Answer | Decision ID |
|----------|--------|-------------|
| Are reference apps MVP? | No, P1 | DEC-002 |
| What is "minimal" session persistence? | In-memory | DEC-003 |
| What is allowlist format? | Tool names + globs | DEC-004 |
| What is a checkpoint? | Step completion | DEC-007 |

### Deferred to Implementation

| Question | Deferral Reason |
|----------|-----------------|
| Electron packaging guidance | Create during example app development |
| Telemetry opt-in | Post-MVP enhancement |
| Retry/recovery APIs | Post-MVP enhancement |

### Unresolved (Requires Investigation)

| Question | Investigation Plan |
|----------|-------------------|
| CLI binary auto-discovery strategy | Spike during Phase 2 |
| Streaming backpressure handling | Profile during integration tests |

---

## Decision Log Reconciliation

### Review Findings vs Decisions

| Review Finding | Source | Resolution |
|----------------|--------|------------|
| Missing SDK_VS_CORE_MATRIX.md | Both | Created |
| Missing HARNESS_API_CONTRACT.md | Both | Created |
| Missing SECURITY_POLICY.md | Both | Created |
| MVP scope conflict (reference apps) | Both | DEC-002: P1 |
| Session persistence undefined | Both | DEC-003: In-memory |
| 5 risks missing from PRD | Opus | Added to PRD.md |
| Prompt injection defense missing | Opus | Added to SECURITY_POLICY.md |
| Phase sequencing (security late) | Opus | DEC-006: Integrated |
| Protocol/contract mismatches | GPT | HARNESS_API_CONTRACT.md aligns |
| Playwright/Electron deps missing | GPT | Added to DEPENDENCIES.md |
| Input validation missing | GPT | DEC-008: SEC-008 added |
| Allowlist format undefined | Both | DEC-004: Defined |
| Approval timeout undefined | GPT | DEC-005: Defined |

### Conflicts Identified and Resolved

| Conflict | Resolution |
|----------|------------|
| PRD MVP vs USER_STORIES P1 (reference apps) | USER_STORIES classification retained |
| "Minimal" persistence ambiguous | Defined as in-memory for MVP |
| Component names inconsistent | ARCHITECTURE.md names canonical |
| Security in Phase 5 vs integrated | Security integrated from Phase 2 |

### Items Not Resolved (Tracked)

| Item | Status | Next Step |
|------|--------|-----------|
| CLI discovery strategy | Deferred | Spike in Phase 2 |
| Backpressure handling | Deferred | Profile in integration tests |
| Electron packaging guide | Deferred | Create with example app |

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Plan Review Synthesis | Initial creation with 10 decisions |
| 2026-01-16 | 1.0.1 | Pre-Handoff Audit | Added DEC-011 (E2E required), DEC-012 (prereqs before build) |
