# Plan Gaps: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Overview

This document identifies gaps, inconsistencies, and open questions across the canonical plan documents for the limerIQ Embedded SDK. Cross-referenced docs: PRD, USER_STORIES, ACCEPTANCE_TESTS, TEST_PLAN, ARCHITECTURE, DEPENDENCIES, IDEAS_BACKLOG, MARKET_RESEARCH.

---

## 1. Missing Requirements

### 1.1 Referenced Documents Not Found (Critical)

The PRD (lines 139-145) references three deliverables that do not exist:

| Document | Purpose | Impact |
|----------|---------|--------|
| `SDK_VS_CORE_MATRIX.md` | SDK-only vs core change classification | Critical for scoping decisions |
| `HARNESS_API_CONTRACT.md` | Input/output contract specification | Critical for SDK API design |
| `SECURITY_POLICY.md` | Security defaults and approval strategy | Critical for security implementation |

**Resolution**: These documents must be created as part of the SDK planning phase.

### 1.2 Functional Requirements Without Direct User Stories

| Requirement | Description | Gap |
|-------------|-------------|-----|
| FR-006, FR-007 | Event streaming and sequence numbers | Covered by US-003, but sequence number requirement is implicit in AC |
| NFR-004 | TypeScript type coverage | US-012 covers this, but no FR explicitly requires it |
| NFR-009 | Documentation completeness | US-015 covers this, but no FR explicitly requires it |

**Resolution**: Consider adding explicit functional requirements or clarifying NFR-to-US mapping.

### 1.3 Security Requirements Not Covered in User Stories

| Requirement | Description | Gap |
|-------------|-------------|-----|
| SEC-005 | Error messages shall not leak sensitive data | No explicit user story |
| SEC-006 | Debug logs shall redact sensitive fields | Partially covered by US-013 (debug logging) |

**Resolution**: Add explicit acceptance criteria to US-013 for redaction behavior.

### 1.4 Market Research Insights Not Addressed

From MARKET_RESEARCH.md:

| Insight | Current Coverage | Gap |
|---------|------------------|-----|
| Prompt injection threats | Not addressed | No SEC requirement for prompt injection defense |
| Role-based access control expectation | Not addressed | No RBAC requirement in PRD |
| Sandbox/directory restrictions | Partially (allowlists) | No explicit directory scoping in allowlist spec |
| Offline/on-device model support | Out of scope | Should be explicitly listed as out-of-scope |

**Resolution**: Add prompt injection considerations to security requirements. Add RBAC to IDEAS_BACKLOG or future scope.

---

## 2. Conflicting Assumptions

### 2.1 MVP Scope vs Priority Mismatch

**Conflict**: PRD MVP Slice (lines 41-46) implies reference apps are part of MVP:
> "Reference CLI app and a barebones Electron example focused on UI event wiring"

However, USER_STORIES classifies these as P1 (not P0):
- US-008: Run CLI reference app (P1)
- US-009: Run Electron reference app (P1)

**Impact**: Unclear whether reference apps are MVP-blocking or post-MVP.

**Resolution**: Either:
1. Promote US-008/US-009 to P0 for MVP, OR
2. Clarify PRD that MVP ships with SDK only; reference apps ship shortly after

### 2.2 Session Persistence Scope

**Conflict**: PRD MVP Slice mentions "Minimal session persistence with resume by sessionId", but:
- USER_STORIES US-006 describes full resume capability with event replay (P0)
- IDEAS_BACKLOG #6 lists "Session Persistence & Resume" as "High Impact, Medium Effort" enhancement

**Impact**: Unclear what "minimal" means vs full session persistence.

**Resolution**: Clarify MVP session persistence scope:
- MVP: In-memory session state, resume within same process lifetime
- Post-MVP: Persistent session state across app restarts (IDEAS_BACKLOG #6)

### 2.3 Component Naming Inconsistencies

| ARCHITECTURE | DEPENDENCIES | TEST_PLAN |
|--------------|--------------|-----------|
| Event Router + Callback Adapter | sdk/events/EventRouter | Event System |
| Approval and Policy Manager | sdk/approvals/ApprovalPolicy | Approval Flow / Security Defaults |
| Binary Locator + Version Guard | sdk/binary/BinaryLocator + sdk/compat/VersionGuard | (not explicit) |
| Error and Lifecycle Supervisor | (not listed) | Error Handling |

**Impact**: Confusion when mapping tests to components.

**Resolution**: Standardize component names across all docs. Recommend using ARCHITECTURE names as canonical.

---

## 3. Test Coverage Gaps

### 3.1 Security Tests Misalignment

| Security Requirement | Test Coverage | Gap |
|----------------------|---------------|-----|
| SEC-001 (Default approval required) | AT-012, security-int-001, security-001 to security-006 | Adequate |
| SEC-002 (Empty allowlist default) | AT-012, security-001 | Adequate |
| SEC-003 (Headless opt-in) | AT-012, security-005, security-int-003 | Adequate |
| SEC-004 (Audit logging) | AT-012 (implicit), security-006, security-int-004 | Adequate |
| SEC-005 (No secret leaks in errors) | error-003, AT-017 | Adequate |
| SEC-006 (Redact debug logs) | debug-003 | Adequate |
| SEC-007 (Denial reason propagation) | AT-008, approval-003, approval-int-003 | Adequate |

**Assessment**: Security test coverage is adequate.

### 3.2 Missing Integration Tests for E2E Scenarios

| E2E Scenario | Integration Test Counterpart | Gap |
|--------------|------------------------------|-----|
| scenario-005 (Session resume) | session-int-001 to session-int-004 | Adequate |
| scenario-006 (Intentional error) | error-int-001 to error-int-003 | Adequate |

**Assessment**: Integration test coverage appears adequate.

### 3.3 Edge Cases Without User Story Mapping

TEST_PLAN defines 25 edge cases (EC-001 to EC-025) but these are not traced to user stories.

**Priority edge cases without clear ownership**:
- EC-005: Multiple concurrent workflows - should be covered by architectural decision
- EC-013: Approval while workflow paused - should be covered by US-006 (resume)
- EC-020: Concurrent resume attempts - should be covered by US-006 (resume)

**Resolution**: Add edge cases to user story acceptance criteria or create separate edge case validation requirements.

### 3.4 UX Tests Without Automation Strategy

TEST_PLAN lists 10 UX tests (UX-001 to UX-010) but:
- No automated validation defined
- Manual test protocol is brief (30 min per test case)
- No pass/fail criteria for subjective UX quality

**Resolution**: Define specific, measurable UX criteria or accept manual qualitative assessment.

---

## 4. Dependency or Risk Mismatches

### 4.1 Risk Coverage Gaps

| ARCHITECTURE Risk | PRD Coverage | Gap |
|-------------------|--------------|-----|
| R-001: SDK/CLI version skew | PRD Risk 1 | Covered |
| R-002: Security misconfiguration | PRD Risk 2 | Covered |
| R-003: Backpressure/memory | PRD Risk 3 | Covered |
| R-004: CLI binary not found | PRD Risk 4 (Electron packaging) | Partial |
| R-005: Session resume events | Not in PRD | **Missing** |
| R-006: Electron packaging | PRD Risk 4 | Covered |
| R-007: Process crash orphaned state | Not in PRD | **Missing** |
| R-008: Multi-session stream mixing | Not in PRD | **Missing** |
| R-009: Error message secret leak | Not in PRD | **Missing** |
| R-010: Platform-specific stdio | Not in PRD | **Missing** |

**Impact**: PRD risk assessment is incomplete compared to ARCHITECTURE.

**Resolution**: Update PRD risks section to include R-005, R-007, R-008, R-009, R-010 or reference ARCHITECTURE.md for complete risk register.

### 4.2 Dependency Gaps

| DEPENDENCIES Module | ARCHITECTURE Component | Gap |
|---------------------|------------------------|-----|
| sdk/validation/InputValidator | Not explicit | ARCHITECTURE should add validation component |
| sdk/protocol/StreamProtocol | Referenced but not componentized | Clarify: shared types vs. component |

**Resolution**: Add InputValidator to ARCHITECTURE component list or clarify it's part of LimeriqClient.

### 4.3 External Dependency Decisions Unmade

| Dependency | Status | Decision Needed |
|------------|--------|-----------------|
| `minimatch` (allowlist globs) | Optional | Use Node glob patterns or minimatch? |
| `dotenv` (env file loading) | Optional | Should SDK load env files or defer to host? |
| `uuid` (session IDs) | Optional | Use crypto.randomUUID() (built-in) or uuid package? |

**Resolution**: Make explicit decisions and document in DEPENDENCIES.md.

---

## 5. Open Questions to Resolve

### 5.1 PRD Open Questions (Unresolved)

From PRD lines 69-76:

| Question | Current Status | Recommendation |
|----------|----------------|----------------|
| 1. CLI auto-discovery vs explicit config | Partially addressed in ARCHITECTURE | Finalize: PATH + explicit override + common paths |
| 2. SDK/CLI version mismatch detection | Addressed in US-010 | Closed |
| 3. Electron packaging guidance | Mentioned as risk | Create ELECTRON_PACKAGING_GUIDE.md |
| 4. Stream backpressure handling | Mentioned in ARCHITECTURE NFRs | Add specific guidance to SDK docs |
| 5. Telemetry support | In IDEAS_BACKLOG only | Decision: In scope for MVP or deferred? |
| 6. Retry/recovery APIs | In IDEAS_BACKLOG only | Decision: In scope for MVP or deferred? |

### 5.2 Architectural Decisions Unmade

| Decision | Options | Impact |
|----------|---------|--------|
| Event buffering strategy | Bounded vs unbounded, size vs time | Memory usage, replay completeness |
| Session storage format | JSON file, SQLite, in-memory only | Resume reliability, complexity |
| Approval timeout behavior | Deny, retry, block | UX, security tradeoffs |
| Multi-session support | One process per session vs pooling | Resource usage, isolation |

**Resolution**: Document decisions in ARCHITECTURE.md or create separate DECISIONS.md.

### 5.3 User Story Ambiguities

| User Story | Ambiguity | Clarification Needed |
|------------|-----------|----------------------|
| US-006 (Resume) | "checkpoint" not defined | What constitutes a resumable checkpoint? |
| US-005 (Questions) | "context" not specified | What context is included with questions? |
| US-007 (Allowlists) | Allowlist format not specified | Tool names only, or also params/paths? |
| US-010 (Compatibility) | "supported version ranges" not defined | Semver? Major-only? Protocol version? |

---

## 6. Cross-Document Alignment Issues

### 6.1 Priority Alignment

| Item | PRD Priority | USER_STORIES Priority | Gap |
|------|--------------|----------------------|-----|
| Reference apps | MVP (implied) | P1 | **Misaligned** |
| TypeScript types | P1 (NFR-004) | P1 (US-012) | Aligned |
| Runtime options | P2 (FR-016) | P2 (US-014) | Aligned |

### 6.2 Scope Alignment

| Feature | PRD In-Scope | USER_STORIES Coverage | Gap |
|---------|--------------|----------------------|-----|
| Browser SDK | Out of scope | Not covered | Aligned |
| Multi-language SDKs | Out of scope | Not covered | Aligned |
| Workflow authoring | Out of scope | Not covered | Aligned |
| Telemetry | Not mentioned | Not covered | **Gap**: Should be explicitly in/out |

### 6.3 Terminology Alignment

| Concept | PRD Term | USER_STORIES Term | ARCHITECTURE Term |
|---------|----------|-------------------|-------------------|
| Main class | LimeriqClient | (implied) | LimeriqClient |
| Run method | runWorkflow() | runWorkflow() | start/run |
| Session ID | sessionId | sessionId | sessionId |
| Event callbacks | onApprovalRequired, onQuestion | Matches | Matches |

**Assessment**: Terminology is generally consistent.

---

## 7. Summary of Critical Gaps

### Must Resolve Before Implementation

1. **Create missing documents**: SDK_VS_CORE_MATRIX.md, HARNESS_API_CONTRACT.md, SECURITY_POLICY.md
2. **Clarify MVP scope**: Are reference apps P0 or P1?
3. **Clarify session persistence MVP scope**: In-memory only or persistent?
4. **Make dependency decisions**: minimatch, dotenv, uuid - use or not?
5. **Resolve open questions**: Electron packaging, telemetry, retry APIs

### Should Resolve Before Implementation

6. **Standardize component names** across docs
7. **Update PRD risks** to match ARCHITECTURE risk register
8. **Add InputValidator** to ARCHITECTURE or clarify its location
9. **Define checkpoint semantics** for session resume
10. **Define allowlist format** (tools only vs tools+params+paths)

### Can Resolve During Implementation

11. Add edge case ownership to user stories
12. Define measurable UX test criteria
13. Create ELECTRON_PACKAGING_GUIDE.md
14. Add prompt injection considerations to security requirements

---

## 8. Recommendations

### Immediate Actions

1. Create SDK_VS_CORE_MATRIX.md - Required for implementation scoping
2. Create HARNESS_API_CONTRACT.md - Required for SDK API design
3. Create SECURITY_POLICY.md - Required for security implementation
4. Update PRD to clarify MVP scope for reference apps
5. Add session persistence scope clarification to US-006

### Pre-Implementation Actions

6. Resolve external dependency decisions (minimatch, dotenv, uuid)
7. Standardize component names (use ARCHITECTURE names)
8. Add missing ARCHITECTURE risks to PRD
9. Define checkpoint and allowlist semantics

### Implementation Phase Actions

10. Add edge case ownership during test implementation
11. Create packaging guides during example app development
12. Update docs as decisions are made

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Automated | Initial gap analysis |
