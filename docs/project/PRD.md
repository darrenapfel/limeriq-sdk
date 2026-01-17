# Product Requirements Document: limerIQ Embedded SDK

## Executive Summary
The limerIQ Embedded SDK enables application developers to run the limeriq CLI "under the hood" in CLI tools, Electron apps, and desktop applications. It provides a Node.js/TypeScript wrapper that spawns the CLI, communicates over stdio using the frozen StreamProtocol v1.0.0, and surfaces interactive steps to host UIs via callbacks. The SDK ships with locked-down security defaults and a clear SDK-only path that minimizes core CLI changes.

## Goal / Outcomes
- Deliver a production-ready Node.js SDK for programmatic workflow execution.
- Enable host applications to surface approvals and questions in their own UI.
- Provide a secure-by-default integration with explicit opt-in for headless approvals.
- Expand limerIQ adoption beyond VSCode to any Node.js desktop/CLI environment.

## Target Users / Personas
- **P0: Enterprise developers** embedding limerIQ in internal tools and products.
- **P1: Internal limerIQ team** building reference apps and validating integrations.
- **P2: Community/OSS developers** creating plugins and experimental apps.

## Success Metrics
- SDK published as `@limeriq/sdk` with full TypeScript types and stable API surface.
- Reference CLI and Electron apps run real workflows end-to-end with approvals/questions.
- Secure defaults: headless approvals disabled unless explicitly configured.
- SDK vs core change matrix documents SDK-only viability for MVP and production.
- A new app can embed limerIQ and run a workflow with < 50 lines of integration code.

## Scope Boundaries
**In scope**:
- Node.js/TypeScript SDK wrapping CLI spawn, stdio transport, and StreamProtocol messages.
- Event/callback API for lifecycle, approvals, questions, and errors.
- Session persistence and resume by sessionId.
- Security policy defaults, allowlists, and headless approvals strategy.
- Reference CLI and Electron example apps.
- Docs for harness contract, SDK vs core matrix, and security policy.

**Out of scope**:
- Browser SDK or web-only environment support.
- New StreamProtocol messages or protocol changes.
- Built-in UI components or rendering libraries.
- Multi-language SDKs beyond Node.js/TypeScript.
- Cloud/SaaS hosting or remote execution services.
- Workflow authoring/editor features in the SDK.

## MVP Slice (4-6 weeks)
- `@limeriq/sdk` with a `LimeriqClient` (or equivalent) that can start/stop workflows, stream events, and respond to approvals/questions.
- Documented input contract (workflow path, prompt, options) and output event model.
- Minimal session persistence with resume by sessionId.
- Reference CLI app and a barebones Electron example focused on UI event wiring.
- Secure defaults with explicit opt-in for headless approvals.

## Constraints
- StreamProtocol is frozen (v1.0.0); compatibility must be preserved.
- Minimize core CLI changes; prefer SDK-only implementation for MVP.
- Node.js 22.5+ required for built-in SQLite when persistence is enabled.
- CLI prompts must use stdin (avoid prompt in command args).
- Prefer top-tier or bottom-tier models in planning artifacts.

## Assumptions
- CLI maintains StreamProtocol v1.0.0 compatibility.
- Stdio transport remains stable across macOS/Windows/Linux.
- App developers can provide or bundle the CLI binary reliably.
- Host apps can implement UI for approvals/questions via callbacks.

## Risks
| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| SDK/CLI version skew | Medium | High | Compatibility checks and clear warnings |
| Security misconfiguration | Medium | Critical | Locked-down defaults and explicit opt-in |
| Long-running workflow backpressure | Low | Medium | Streaming architecture and throttling guidance |
| Electron packaging complexity | Medium | Medium | Documented packaging guidance and sample app |
| Session resume event replay failures | Medium | Medium | Monotonic sequence tracking; bounded replay buffer |
| Process crash orphaned session state | Medium | Medium | Supervisor detects exit and marks terminal; cleanup on crash |
| Multi-session stream mixing | Medium | Medium | Enforce one CLI process per session; isolate transports |
| Error messages leak secrets | Low | High | Redaction layer for tokens/credentials |
| Platform-specific stdio behavior | Low | Medium | Cross-platform test matrix; document platform requirements |

*Review Adjustment (2026-01-16): Added R-005, R-007, R-008, R-009, R-010 from ARCHITECTURE.md per plan review findings.*

## Open Questions
- How should the SDK auto-discover the CLI binary vs explicit configuration?
- How will SDK/CLI version mismatches be detected and surfaced?
- What Electron packaging guidance is required (bundle CLI vs external dependency)?
- How should stream backpressure and large output be handled?
- Should telemetry be supported, and if so, opt-in only?
- What retry/recovery APIs are required beyond basic session resume?

## Requirements

### Functional Requirements

| ID | Requirement | Priority | User Story |
|----|-------------|----------|------------|
| FR-001 | SDK shall accept explicit CLI binary path configuration | P0 | US-001 |
| FR-002 | SDK shall resolve CLI from system PATH if no explicit path provided | P0 | US-001 |
| FR-003 | SDK shall validate CLI binary exists before workflow execution | P0 | US-001 |
| FR-004 | SDK shall return sessionId and lifecycle handle on workflow start | P0 | US-002 |
| FR-005 | SDK shall validate workflow file exists before spawning CLI | P0 | US-002 |
| FR-006 | SDK shall emit streaming lifecycle events (started, step, completed) | P0 | US-003 |
| FR-007 | SDK shall assign monotonic sequence numbers to all events | P0 | US-003 |
| FR-008 | SDK shall invoke approval callback with tool details and rationale | P0 | US-004 |
| FR-009 | SDK shall support approve/deny responses with optional reason | P0 | US-004 |
| FR-010 | SDK shall invoke question callback with prompt and context | P0 | US-005 |
| FR-011 | SDK shall support multi-turn question flows with context preservation | P0 | US-005 |
| FR-012 | SDK shall support session resume from sessionId | P0 | US-006 |
| FR-013 | SDK shall replay pending events on session resume | P0 | US-006 |
| FR-014 | SDK shall require explicit approval for all tools by default | P0 | US-007 |
| FR-015 | SDK shall support configurable tool allowlists | P0 | US-007 |
| FR-016 | SDK shall support runtime options (cwd, model, env) | P2 | US-014 |
| FR-017 | SDK shall detect and warn on CLI version incompatibility | P1 | US-010 |

### Non-Functional Requirements

| ID | Requirement | Target | Priority |
|----|-------------|--------|----------|
| NFR-001 | SDK startup time | <500ms | P1 |
| NFR-002 | Memory usage (idle) | <100MB | P1 |
| NFR-003 | Event delivery latency | <100ms from CLI emit | P0 |
| NFR-004 | TypeScript type coverage | 100% public API | P1 |
| NFR-005 | Unit test coverage | ≥80% | P1 |
| NFR-006 | Integration test coverage | ≥60% | P1 |
| NFR-007 | Node.js version support | 22.5+ | P0 |
| NFR-008 | Platform support | macOS, Linux, Windows | P1 |
| NFR-009 | Documentation completeness | All features documented | P2 |
| NFR-010 | Getting-started code size | <50 LOC | P2 |

### Security Requirements

| ID | Requirement | Priority | User Story |
|----|-------------|----------|------------|
| SEC-001 | Default mode requires explicit approval for all tool executions | P0 | US-007 |
| SEC-002 | Allowlists are empty by default | P0 | US-007 |
| SEC-003 | Headless approvals require explicit opt-in | P0 | US-007 |
| SEC-004 | All security decisions are logged for audit | P0 | US-007 |
| SEC-005 | Error messages shall not leak sensitive data (tokens, secrets) | P1 | US-011 |
| SEC-006 | Debug logs shall redact sensitive fields | P1 | US-013 |
| SEC-007 | Denial reasons shall be propagated and auditable | P0 | US-004 |

### Observability Requirements

| ID | Requirement | Priority | User Story |
|----|-------------|----------|------------|
| OBS-001 | Debug logging toggleable via option or environment variable | P1 | US-013 |
| OBS-002 | Protocol traffic logged with timestamps when debug enabled | P1 | US-013 |
| OBS-003 | Security audit log captures approval/denial decisions | P0 | US-007 |
| OBS-004 | Error messages include actionable resolution hints | P1 | US-011 |
| OBS-005 | Version compatibility warnings surfaced at startup | P1 | US-010 |

## Related Documents
- `docs/project/USER_STORIES.md`
- `docs/project/SDK_VS_CORE_MATRIX.md`
- `docs/project/HARNESS_API_CONTRACT.md`
- `docs/project/SECURITY_POLICY.md`
- `docs/project/ACCEPTANCE_TESTS.md`
- `docs/project/ARCHITECTURE.md`
