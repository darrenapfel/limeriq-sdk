# Harness Plan: limerIQ Embedded SDK

**CANONICAL** | **Version**: 1.0.0 | **Date**: 2026-01-16

## Executive Summary

This document provides a complete 5-phase implementation roadmap for the limerIQ Embedded SDK. The plan enables application developers to embed the limerIQ CLI in CLI tools, Electron apps, and desktop applications through a TypeScript-first SDK wrapper.

**Key Insight**: 100% of MVP features are SDK-only. Zero core CLI changes required. The StreamProtocol v1.0.0 is FROZEN and provides all 27+ message types needed.

**Timeline**: 4-6 weeks for MVP (Phases 1-2 + Security defaults from Phase 5)

**Classification Summary** (from SDK_VS_CORE_MATRIX.md):

| Phase | Total Features | SDK-ONLY | SDK+CONFIG | CORE-MINOR | CORE-PROTOCOL |
|-------|----------------|----------|------------|------------|---------------|
| Phase 1: Harness Spec | 12 | 12 | 0 | 0 | 0 |
| Phase 2: SDK Wrapper | 18 | 18 | 0 | 0 | 0 |
| Phase 3: Harness Skill | 6 | 6 | 0 | 0 | 0 |
| Phase 4: Example Apps | 7 | 7 | 0 | 0 | 0 |
| Phase 5: Security | 9 | 8 | 1 | 0 | 0 |
| **TOTAL** | **52** | **51** | **1** | **0** | **0** |

---

## Phase 1: Harness Specification (Input/Output Contract)

### Objectives

1. Define the complete input contract for starting workflows (path, prompt, model, cwd, env, timeout)
2. Define the complete output contract using StreamProtocol events (lifecycle, messages, tools, errors)
3. Establish event sequencing and replay buffer semantics
4. Document lifecycle state machine (created → running → paused → completed/failed/stopped)

### Deliverables

| # | Deliverable | Type | Description |
|---|-------------|------|-------------|
| 1.1 | Input Contract Schema | API | TypeScript interfaces for `RunWorkflowOptions`, `ResumeOptions` |
| 1.2 | Output Event Schema | API | TypeScript interfaces for all 16 SDK event types |
| 1.3 | Lifecycle State Machine | DOC | Visual diagram and transition rules |
| 1.4 | Protocol Mapping Tables | DOC | SDK ↔ StreamProtocol message mappings |
| 1.5 | HARNESS_API_CONTRACT.md | DOC | Canonical reference (already complete - see source) |

**Source**: [HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md) Sections 1-6

### Dependencies

| Dependency | Type | Status | Risk |
|------------|------|--------|------|
| StreamProtocol v1.0.0 types | Internal | Available | Low: Protocol is FROZEN |
| CLI flags (`--workflow`, `--prompt`, `--model`, `--session-id`, `--output-mode`, `--stdio`) | Internal | Available | Low: All flags exist |
| OrchestratorClient reference | Internal | Available | None: Proven pattern |

### Risks and Assumptions

| Risk/Assumption | Likelihood | Impact | Mitigation |
|-----------------|------------|--------|------------|
| Protocol drift between CLI versions | Low | Medium | Version detection + compatibility warnings |
| Out-of-order events on network issues | Low | Low | SDK assigns monotonic sequence IDs |
| Dropped events on crash | Medium | Low | Replay buffer with configurable size |

**Assumptions**:
- StreamProtocol v1.0.0 remains frozen
- CLI maintains backward compatibility
- Node.js 22.5+ is required for built-in features

### Acceptance Criteria

| ID | Criterion | Verification Method |
|----|-----------|---------------------|
| AC-1.1 | All 12 input contract features defined with TypeScript types | Type compilation |
| AC-1.2 | All 16 SDK event types map to StreamProtocol messages | Unit tests |
| AC-1.3 | Lifecycle state machine covers all transitions | State machine tests |
| AC-1.4 | Event sequence numbers are monotonically increasing | Integration tests |
| AC-1.5 | API contract document passes peer review | Review sign-off |

### SDK vs Core Classification

| # | Component | Classification | Rationale |
|---|-----------|----------------|-----------|
| 1.1 | Workflow path input | SDK-ONLY | CLI accepts `--workflow` flag |
| 1.2 | Prompt input | SDK-ONLY | CLI accepts prompt via stdin |
| 1.3 | Model override | SDK-ONLY | CLI accepts `--model` flag |
| 1.4 | Working directory | SDK-ONLY | `child_process.spawn({ cwd })` |
| 1.5 | Environment variables | SDK-ONLY | `child_process.spawn({ env })` |
| 1.6 | Output mode selection | SDK-ONLY | CLI accepts `--output-mode` |
| 1.7 | Timeout configuration | SDK-ONLY | SDK-side process timeout |
| 1.8 | Event streaming output | SDK-ONLY | StreamProtocol message-batch, node-update |
| 1.9 | Final outputs capture | SDK-ONLY | StreamProtocol workflow-completed |
| 1.10 | Error events | SDK-ONLY | StreamProtocol workflow-failed, error |
| 1.11 | Lifecycle state mapping | SDK-ONLY | SDK derives from protocol messages |
| 1.12 | Event sequencing | SDK-ONLY | SDK assigns sequence IDs |

---

## Phase 2: SDK Wrapper Implementation (Node First)

### Objectives

1. Implement `LimeriqClient` class as the primary SDK interface
2. Handle CLI binary discovery and version detection
3. Implement stdio JSON transport with strict message parsing
4. Expose callback interfaces for approvals, questions, and events
5. Manage session lifecycle (start, stop, resume)
6. Generate TypeScript types from StreamProtocol definitions

### Deliverables

| # | Deliverable | Type | Description |
|---|-------------|------|-------------|
| 2.1 | `@limeriq/sdk` npm package | CODE | Published package with LimeriqClient |
| 2.2 | Binary locator module | CODE | CLI discovery via PATH, explicit path, version check |
| 2.3 | Stdio transport module | CODE | JSON-over-stdio with newline delimiting |
| 2.4 | Message parser module | CODE | Parse 27+ StreamProtocol message types |
| 2.5 | Session manager module | CODE | Session ID generation, state tracking, resume |
| 2.6 | Event emitter module | CODE | Event sequencing, replay buffer, callbacks |
| 2.7 | TypeScript type definitions | CODE | Complete types for SDK API |
| 2.8 | SDK API documentation | DOC | README, API docs, examples |

**Source**: [HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md) Sections 1-3, 8

### Dependencies

| Dependency | Type | Status | Risk |
|------------|------|--------|------|
| Phase 1 contracts | Internal | Prerequisite | None |
| Node.js 22.5+ | External | Required | Low: Standard version |
| StreamProtocol.ts types | Internal | Available | None |
| `child_process` module | External | Node core | None |
| `crypto` module | External | Node core | None |

### Risks and Assumptions

| Risk/Assumption | Likelihood | Impact | Mitigation |
|-----------------|------------|--------|------------|
| CLI binary not in PATH | Medium | Medium | Document explicit `cliPath` option |
| Platform-specific spawn behavior | Medium | Medium | Add OS-specific tests (Linux, macOS, Windows) |
| Malformed protocol frames | Low | Medium | Strict parser with clear error messages |
| Session resume edge cases | Medium | Low | Thorough testing of resume scenarios |
| Memory pressure from event buffer | Medium | Medium | Enforce size limits on replay buffer |

**Assumptions**:
- Zero runtime dependencies (Node core only)
- Users have limeriq CLI installed
- Session state is in-memory for MVP (persistence is post-MVP)

### Acceptance Criteria

| ID | Criterion | Verification Method |
|----|-----------|---------------------|
| AC-2.1 | `LimeriqClient` can start workflow and receive events | Integration test |
| AC-2.2 | CLI binary detected from PATH or explicit path | Unit tests |
| AC-2.3 | CLI version mismatch produces warning | Unit test |
| AC-2.4 | All 27+ message types parsed correctly | Parser unit tests |
| AC-2.5 | Session resume works after graceful stop | E2E test |
| AC-2.6 | Approval callback receives requests and returns responses | Integration test |
| AC-2.7 | Question callback receives requests and returns responses | Integration test |
| AC-2.8 | Event replay buffer respects size limits | Unit test |
| AC-2.9 | Graceful shutdown completes cleanup | Integration test |
| AC-2.10 | Package publishes to npm successfully | CI/CD test |

### SDK vs Core Classification

| # | Component | Classification | Rationale |
|---|-----------|----------------|-----------|
| 2.1 | CLI binary discovery | SDK-ONLY | `which` / `where` / explicit path |
| 2.2 | CLI version detection | SDK-ONLY | `limeriq --version` subprocess |
| 2.3 | Process spawn | SDK-ONLY | Node.js `child_process.spawn` |
| 2.4 | Stdio JSON transport | SDK-ONLY | Newline-delimited JSON over stdin/stdout |
| 2.5 | Message parsing | SDK-ONLY | Parse StreamProtocol messages |
| 2.6 | Session ID generation | SDK-ONLY | `crypto.randomUUID()` |
| 2.7 | Session ID passing | SDK-ONLY | CLI accepts `--session-id` flag |
| 2.8 | Session resume | SDK-ONLY | CLI accepts session ID for resume |
| 2.9 | Event sequencing | SDK-ONLY | SDK maintains monotonic counter |
| 2.10 | Event replay buffer | SDK-ONLY | SDK-side bounded ring buffer |
| 2.11 | Approval callback mapping | SDK-ONLY | StreamProtocol approval-request |
| 2.12 | Approval response sending | SDK-ONLY | StreamProtocol approval-response |
| 2.13 | Question callback mapping | SDK-ONLY | StreamProtocol question-request |
| 2.14 | Question response sending | SDK-ONLY | StreamProtocol question-response |
| 2.15 | Stop workflow | SDK-ONLY | StreamProtocol stop-workflow |
| 2.16 | TypeScript type generation | SDK-ONLY | Derive from StreamProtocol types |
| 2.17 | Error categorization | SDK-ONLY | SDK parses messages, adds hints |
| 2.18 | Graceful shutdown | SDK-ONLY | SIGTERM handling, cleanup |

---

## Phase 3: Harness Skill (Agent Documentation)

### Objectives

1. Create skill documentation for AI agents to operate limerIQ as a harness
2. Provide workflow templates for common embedding scenarios
3. Document best practices for harness operation
4. Include error handling patterns and security guidance

### Deliverables

| # | Deliverable | Type | Description |
|---|-------------|------|-------------|
| 3.1 | `limeriq-harness` skill | SKILL | Claude/Codex/Gemini skill for harness operation |
| 3.2 | Workflow templates | YAML | 5-10 embedding scenario templates |
| 3.3 | Best practices guide | DOC | Operational patterns for harness use |
| 3.4 | Error handling patterns | DOC | Common errors and resolution strategies |
| 3.5 | Security guidance | DOC | Safe harness operation guidelines |
| 3.6 | Operational playbook | DOC | Step-by-step harness operation |

### Dependencies

| Dependency | Type | Status | Risk |
|------------|------|--------|------|
| Phase 2 SDK | Internal | Prerequisite | None |
| Skill installation infrastructure | Internal | Available | None: Uses existing skill paths |
| Template validation | Internal | Available | None: MCP validator exists |

### Risks and Assumptions

| Risk/Assumption | Likelihood | Impact | Mitigation |
|-----------------|------------|--------|------------|
| Documentation drift from SDK changes | Medium | Medium | Version docs with SDK releases |
| Template incompatibility with future CLI | Low | Low | CI validation of templates |
| Skill not discoverable by agents | Low | Low | Document installation paths clearly |

**Assumptions**:
- Skill installation paths exist (`~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/skills/`)
- Agents can invoke SDK programmatically
- Documentation is sufficient for agent operation

### Acceptance Criteria

| ID | Criterion | Verification Method |
|----|-----------|---------------------|
| AC-3.1 | Skill installs to all provider skill paths | Installation script |
| AC-3.2 | All workflow templates pass validation | MCP validator |
| AC-3.3 | Best practices cover 90% of common scenarios | Coverage review |
| AC-3.4 | Error handling patterns match SDK error codes | Cross-reference |
| AC-3.5 | Security guidance aligns with SECURITY_POLICY | Cross-reference |
| AC-3.6 | Agent can successfully operate harness using skill | E2E test with agent |

### SDK vs Core Classification

| # | Component | Classification | Rationale |
|---|-----------|----------------|-----------|
| 3.1 | Skill documentation | SDK-ONLY | Markdown files only |
| 3.2 | Workflow templates | SDK-ONLY | YAML examples only |
| 3.3 | Best practices guide | SDK-ONLY | Documentation only |
| 3.4 | Error handling patterns | SDK-ONLY | Documentation only |
| 3.5 | Security guidance | SDK-ONLY | Documentation only |
| 3.6 | Operational playbook | SDK-ONLY | Documentation only |

---

## Phase 4: Example Applications (CLI + Electron)

### Objectives

1. Build CLI reference application demonstrating full SDK integration
2. Build Electron reference application with native approval/question UI
3. Provide example implementations for all callback interfaces
4. Document UI event wiring patterns

### Deliverables

| # | Deliverable | Type | Description |
|---|-------------|------|-------------|
| 4.1 | CLI reference app | CODE | Node.js app consuming SDK with terminal UI |
| 4.2 | Electron reference app | CODE | Electron app with native dialogs |
| 4.3 | Approval UI example | CODE | Sample `onApprovalRequired` implementation |
| 4.4 | Question UI example | CODE | Sample `onQuestion` implementation |
| 4.5 | Progress display example | CODE | Sample `onEvent` for progress rendering |
| 4.6 | Error handling example | CODE | Sample `onError` with recovery |
| 4.7 | UI event wiring docs | DOC | Patterns for connecting SDK to UI |

**Source**: [HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md) Section 8 (Usage Examples)

### Dependencies

| Dependency | Type | Status | Risk |
|------------|------|--------|------|
| Phase 2 SDK | Internal | Prerequisite | None |
| Electron framework | External | Stable | Medium: Packaging differences |
| Terminal UI libraries (optional) | External | Available | Low: Can use Node readline |

### Risks and Assumptions

| Risk/Assumption | Likelihood | Impact | Mitigation |
|-----------------|------------|--------|------------|
| Electron packaging differences across OS | Medium | Medium | Test on Linux, macOS, Windows |
| IPC communication complexity | Low | Low | Use proven patterns from Electron docs |
| CLI UX limitations | Low | Low | Document terminal UI best practices |

**Assumptions**:
- Users have Node.js and npm installed
- Electron app targets desktop platforms (not mobile)
- Examples prioritize clarity over production optimization

### Acceptance Criteria

| ID | Criterion | Verification Method |
|----|-----------|---------------------|
| AC-4.1 | CLI app runs workflow and displays progress | Manual test |
| AC-4.2 | CLI app handles approval prompts interactively | Manual test |
| AC-4.3 | Electron app runs on Linux, macOS, Windows | CI builds |
| AC-4.4 | Electron approval dialog shows tool/rationale | Manual test |
| AC-4.5 | Electron question dialog returns user input | Manual test |
| AC-4.6 | Progress updates render in real-time | Manual test |
| AC-4.7 | Error recovery demonstrates retry pattern | E2E test |

### SDK vs Core Classification

| # | Component | Classification | Rationale |
|---|-----------|----------------|-----------|
| 4.1 | CLI reference app | SDK-ONLY | Node.js app consuming SDK |
| 4.2 | Electron reference app | SDK-ONLY | Electron app consuming SDK |
| 4.3 | Approval UI example | SDK-ONLY | Sample callback implementation |
| 4.4 | Question UI example | SDK-ONLY | Sample callback implementation |
| 4.5 | Progress display example | SDK-ONLY | Sample event handler |
| 4.6 | Error handling example | SDK-ONLY | Sample error handler |
| 4.7 | UI event wiring docs | SDK-ONLY | Documentation only |

---

## Phase 5: Security Defaults

### Objectives

1. Implement secure-by-default approval policy (empty allowlist = all tools require approval)
2. Provide tool and path allowlist semantics with glob patterns
3. Support headless approval mode for CI/automation (explicit opt-in)
4. Implement secret redaction in logs and error messages
5. Provide prompt injection detection (advisory, non-blocking)
6. Enable comprehensive audit logging

### Deliverables

| # | Deliverable | Type | Description |
|---|-------------|------|-------------|
| 5.1 | Tool allowlist module | CODE | Exact, glob, and command-specific patterns |
| 5.2 | Path allowlist module | CODE | Glob patterns with negation support |
| 5.3 | Default deny policy | CODE | Empty allowlist = callback required |
| 5.4 | Headless approval mode | CODE | Auto-approve within allowlist |
| 5.5 | Approval timeout | CODE | Configurable callback timeout |
| 5.6 | Audit logging module | CODE | JSON lines format with SIEM support |
| 5.7 | Secret redaction module | CODE | Pattern-based sensitive data masking |
| 5.8 | Input validation module | CODE | Workflow, prompt, session ID validation |
| 5.9 | Prompt injection detector | CODE | Pattern detection with warning callback |
| 5.10 | SECURITY_POLICY.md | DOC | Canonical reference (already complete) |

**Source**: [SECURITY_POLICY.md](./SECURITY_POLICY.md) Sections 1-9

### Dependencies

| Dependency | Type | Status | Risk |
|------------|------|--------|------|
| Phase 2 SDK | Internal | Prerequisite | None |
| `minimatch` semantics | External | Well-documented | Low: Standard glob library |
| `LIMERIQ_HEADLESS_APPROVALS` env var | Internal | Available | None: Env var exists |

### Risks and Assumptions

| Risk/Assumption | Likelihood | Impact | Mitigation |
|-----------------|------------|--------|------------|
| Misconfigured allowlists | Medium | High | Document secure patterns, warn on broad configs |
| False positives in injection detection | Low | Low | Advisory only, host decides action |
| Redaction pattern misses | Medium | Medium | Allow custom patterns, warn on known gaps |
| Audit log storage/retention | N/A | N/A | Host responsibility |

**Assumptions**:
- Security is SDK responsibility, not CLI (SDK-side enforcement)
- Audit retention is host application responsibility
- Headless mode is for trusted automation environments only

### Acceptance Criteria

| ID | Criterion | Verification Method |
|----|-----------|---------------------|
| AC-5.1 | Empty allowlist requires callback for all tools | Unit test |
| AC-5.2 | Glob patterns match expected tools | Pattern unit tests |
| AC-5.3 | Path patterns support negation (`!`) | Unit test |
| AC-5.4 | Headless mode auto-approves allowlisted tools | Integration test |
| AC-5.5 | Non-allowlisted tools denied in headless mode | Integration test |
| AC-5.6 | Approval timeout triggers denial | Unit test |
| AC-5.7 | Audit log captures all security events | Integration test |
| AC-5.8 | Secret redaction masks sensitive patterns | Unit test |
| AC-5.9 | Injection patterns trigger warning callback | Unit test |
| AC-5.10 | Security checklist items all verifiable | Review |

### SDK vs Core Classification

| # | Component | Classification | Rationale |
|---|-----------|----------------|-----------|
| 5.1 | Tool allowlist | SDK-ONLY | SDK checks before forwarding approval |
| 5.2 | Path allowlist | SDK-ONLY | SDK validates paths in requests |
| 5.3 | Default deny policy | SDK-ONLY | SDK policy: empty allowlist = callback |
| 5.4 | Headless approval mode | SDK+CONFIG | SDK config + `LIMERIQ_HEADLESS_APPROVALS` env |
| 5.5 | Approval timeout | SDK-ONLY | SDK-side timeout on callback |
| 5.6 | Audit logging | SDK-ONLY | SDK logs all decisions |
| 5.7 | Secret redaction | SDK-ONLY | SDK filters sensitive patterns |
| 5.8 | Input validation | SDK-ONLY | SDK validates inputs |
| 5.9 | Prompt injection detection | SDK-ONLY | SDK scans for patterns (advisory) |

---

## Implementation Order and Dependencies

```
Phase 1: Harness Spec ─────────────────┐
(1-2 weeks)                            │
                                       ▼
                              ┌─────────────────┐
                              │   Phase 2: SDK   │
                              │   (2-3 weeks)    │
                              └────────┬────────┘
                                       │
          ┌────────────────────────────┼────────────────────────────┐
          │                            │                            │
          ▼                            ▼                            ▼
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│ Phase 3: Skill  │         │ Phase 4: Apps   │         │ Phase 5: Security│
│ (1 week)        │         │ (1-2 weeks)     │         │ (1 week MVP)     │
└─────────────────┘         └─────────────────┘         └─────────────────┘
```

### Critical Path

1. **Phase 1** (1-2 weeks): Contracts must be finalized before SDK implementation
2. **Phase 2** (2-3 weeks): Core SDK must work before examples or skill
3. **Phase 5 Security** (1 week): MVP security defaults required before shipping

### Parallel Work (After Phase 2)

- **Phase 3** (Skill) can proceed independently
- **Phase 4** (Examples) can proceed independently
- **Phase 5** (Security) should be completed for MVP

---

## MVP Definition

**MVP Scope** (4-6 weeks):
- Phase 1: Complete
- Phase 2: Complete
- Phase 5: Security defaults (5.1-5.5, 5.8)

**Post-MVP**:
- Phase 3: Harness skill
- Phase 4: Reference apps
- Phase 5: Audit logging, redaction, injection detection (5.6, 5.7, 5.9)

---

## Security Requirements Mapping

| Req ID | Requirement | Phase | Implementation |
|--------|-------------|-------|----------------|
| SEC-001 | Default approval required | 5 | Empty `allowlist` default |
| SEC-002 | Empty allowlist default | 5 | `allowlist: []` in `SECURE_DEFAULTS` |
| SEC-003 | Headless opt-in | 5 | `headlessApprovals: false` default |
| SEC-004 | Audit logging | 5 | `AuditEntry` structure |
| SEC-005 | No secret leaks | 5 | Redaction layer |
| SEC-006 | Redact debug logs | 5 | `REDACTION_RULES` |
| SEC-007 | Denial propagation | 5 | `reason` field in events |
| SEC-008 | Input validation | 5 | Workflow, prompt, session validation |
| SEC-009 | Prompt injection detection | 5 | `INJECTION_PATTERNS` with warning |

---

## Interactive Steps: UI Surfacing Strategy

Interactive steps (questions, multi-turn conversations) are surfaced to app UIs through the callback system:

### Question Flow

```
CLI (question-request) → SDK (parse) → App (onQuestion callback)
                                                    │
                                                    ▼
                                            [Show UI Dialog]
                                                    │
                                                    ▼
App (QuestionResponse) → SDK (format) → CLI (question-response)
```

### Approval Flow

```
CLI (approval-request) → SDK (check allowlist) → [Auto-approve?]
                                                       │
                                            ┌──────────┴──────────┐
                                            │                     │
                                         YES (in allowlist)    NO (not in allowlist)
                                            │                     │
                                            ▼                     ▼
                                    [Auto-approve]        App (onApprovalRequired)
                                            │                     │
                                            │                     ▼
                                            │             [Show UI Dialog]
                                            │                     │
                                            │                     ▼
                                            └─────────────────────┘
                                                       │
                                                       ▼
                                    SDK → CLI (approval-response)
```

### UI Integration Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| **Inline** | Display in main content area | CLI apps with streaming output |
| **Modal** | Blocking dialog requiring response | Electron approval dialogs |
| **Toast/Notification** | Non-blocking notification | Progress updates |
| **Panel** | Dedicated UI section | Real-time event stream |

See [HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md) Section 8.5 for Electron IPC example.

---

## Competitive Parallel Planning Pattern

For complex design decisions within implementation, use the proven pattern:

```yaml
# Pattern: Competitive Independent Thinking + Synthesis
parallel_gateway:
  type: parallel-gateway
  branches:
    - approach_a  # Independent analysis
    - approach_b  # Independent analysis
  integration_step: synthesis

synthesis:
  type: integration
  gateway: parallel_gateway
  disposition: synthesize
  instructions: |
    Evaluate both approaches objectively.
    Select best elements from each.
    Produce unified recommendation.
```

This pattern is recommended for:
- Architecture decisions (e.g., session persistence strategy)
- Security trade-offs (e.g., allowlist granularity)
- UX decisions (e.g., approval UI patterns)

---

## Glossary

| Term | Definition |
|------|------------|
| **Harness** | The SDK wrapper that embeds limerIQ CLI in applications |
| **StreamProtocol** | The FROZEN stdio message protocol between CLI and extension/SDK |
| **Allowlist** | Pre-approved tools/paths that don't require callback |
| **Headless Mode** | Automated approval mode for CI/automation |
| **Session** | A workflow execution instance with unique ID |
| **Callback** | Host application function invoked by SDK for approvals/questions |

---

## References

| Document | Purpose |
|----------|---------|
| [SDK_VS_CORE_MATRIX.md](./SDK_VS_CORE_MATRIX.md) | Feature classification (SDK-only vs core) |
| [HARNESS_API_CONTRACT.md](./HARNESS_API_CONTRACT.md) | Complete API contract |
| [SECURITY_POLICY.md](./SECURITY_POLICY.md) | Security model and defaults |
| [FOUNDATION_PACKET.md](./FOUNDATION_PACKET.md) | Project overview and handoff |

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Harness Plan Step | Initial creation from synthesis of SDK_VS_CORE_MATRIX, HARNESS_API_CONTRACT, SECURITY_POLICY, FOUNDATION_PACKET |
