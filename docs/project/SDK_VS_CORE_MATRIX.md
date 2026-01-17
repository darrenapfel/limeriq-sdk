# SDK vs Core Change Matrix: limerIQ Embedded SDK

**CANONICAL** | **Version**: 2.0.0 | **Date**: 2026-01-16

## Executive Summary

This matrix analyzes every SDK capability to determine if it can be built **purely as an SDK wrapper** over the existing CLI, or if it requires **core CLI modifications**. The analysis is based on a systematic audit of the StreamProtocol v1.0.0 (FROZEN), existing CLI flags, and the proven OrchestratorClient pattern.

**Bottom Line**: 100% of MVP features are SDK-only. Zero core changes required.

---

## Classification Framework

### Decision Criteria

| Classification | Definition | Risk Level |
|----------------|------------|------------|
| **SDK-ONLY** | Implementable entirely in the SDK wrapper using existing CLI capabilities | Low |
| **SDK+CONFIG** | SDK implementation with optional CLI configuration (env vars, flags) | Low |
| **CORE-MINOR** | Requires CLI change that doesn't modify StreamProtocol | Medium |
| **CORE-PROTOCOL** | Requires StreamProtocol modification (BLOCKED without major review) | Critical |

### Assessment Method

For each feature:
1. Does StreamProtocol v1.0.0 already provide required messages? → SDK-ONLY
2. Does CLI accept required flags/inputs? → SDK-ONLY
3. Can behavior be implemented by SDK-side processing? → SDK-ONLY
4. Does it require new message types? → CORE-PROTOCOL (blocked)
5. Does it require new CLI flags without protocol change? → CORE-MINOR

---

## Feature Matrix by Phase

### Phase 1: Harness Specification (Input/Output Contract)

| # | Component | SDK-only | Core Change | Rationale | Risks |
|---|-----------|----------|-------------|-----------|-------|
| 1.1 | Workflow path input | Yes | No | CLI accepts `--workflow` flag, also via stdin JSON | Low: CLI flag changes; mitigate with version check |
| 1.2 | Prompt input | Yes | No | CLI accepts prompt via stdin (required for large prompts) | None |
| 1.3 | Model override | Yes | No | CLI accepts `--model` flag | None |
| 1.4 | Working directory | Yes | No | `child_process.spawn({ cwd })` | None |
| 1.5 | Environment variables | Yes | No | `child_process.spawn({ env })` | None |
| 1.6 | Output mode selection | Yes | No | CLI accepts `--output-mode full|output` | None |
| 1.7 | Timeout configuration | Yes | No | SDK-side process timeout | None |
| 1.8 | Event streaming output | Yes | No | StreamProtocol: `message-batch`, `node-update`, lifecycle events | Low: protocol drift; mitigate with compatibility matrix |
| 1.9 | Final outputs capture | Yes | No | StreamProtocol: `workflow-completed` includes outputs | None |
| 1.10 | Error events | Yes | No | StreamProtocol: `workflow-failed`, `error` messages | None |
| 1.11 | Lifecycle state mapping | Yes | No | SDK derives states from protocol messages and session lifecycle | Low: out-of-order events; mitigate with sequencing |
| 1.12 | Event sequencing | Yes | No | SDK assigns monotonic sequence IDs | Low: dropped events on crash; mitigate with replay buffer |

**Phase 1 Summary**: 12/12 SDK-ONLY

---

### Phase 2: SDK Wrapper Implementation

| # | Component | SDK-only | Core Change | Rationale | Risks |
|---|-----------|----------|-------------|-----------|-------|
| 2.1 | CLI binary discovery | Yes | No | `which` / `where` / explicit path config | Medium: PATH mismatch across OS; document overrides |
| 2.2 | CLI version detection | Yes | No | `limeriq --version` subprocess call | Low: version skew; warn on incompatibility |
| 2.3 | Process spawn | Yes | No | Node.js `child_process.spawn` | Medium: platform edge cases; add OS-specific tests |
| 2.4 | Stdio JSON transport | Yes | No | Newline-delimited JSON over stdin/stdout | Medium: malformed frames; add strict parser + errors |
| 2.5 | Message parsing | Yes | No | Parse StreamProtocol messages (27+ types) | None |
| 2.6 | Session ID generation | Yes | No | `crypto.randomUUID()` in SDK | None |
| 2.7 | Session ID passing | Yes | No | CLI accepts `--session-id` flag | None |
| 2.8 | Session resume | Yes | No | CLI accepts session ID for resume | Medium: stale sessions; detect resumable state |
| 2.9 | Event sequencing | Yes | No | SDK maintains monotonic counter | None |
| 2.10 | Event replay buffer | Yes | No | SDK-side bounded ring buffer | Medium: memory pressure; enforce size limits |
| 2.11 | Approval callback mapping | Yes | No | StreamProtocol: `approval-request` → callback | Low: callback latency; handle timeouts |
| 2.12 | Approval response sending | Yes | No | StreamProtocol: `approval-response` message | None |
| 2.13 | Question callback mapping | Yes | No | StreamProtocol: `question-request` → callback | Low: callback latency; handle timeouts |
| 2.14 | Question response sending | Yes | No | StreamProtocol: `question-response` message | None |
| 2.15 | Stop workflow | Yes | No | StreamProtocol: `stop-workflow` message | Low: CLI ignores stop; ensure timeout fallback |
| 2.16 | TypeScript type generation | Yes | No | Derive from StreamProtocol type definitions | Low: type drift; keep schema versioned |
| 2.17 | Error categorization | Yes | No | SDK parses error messages, adds resolution hints | Medium: error string parsing is brittle |
| 2.18 | Graceful shutdown | Yes | No | SIGTERM handling, cleanup | None |

**Phase 2 Summary**: 18/18 SDK-ONLY

---

### Phase 3: Harness Skill (Agent Documentation)

| # | Component | SDK-only | Core Change | Rationale | Risks |
|---|-----------|----------|-------------|-----------|-------|
| 3.1 | Skill documentation | Yes | No | Markdown files only | Low: docs drift; version with SDK |
| 3.2 | Workflow templates | Yes | No | YAML examples only | Low: template incompatibility; CI validation |
| 3.3 | Best practices guide | Yes | No | Documentation only | None |
| 3.4 | Error handling patterns | Yes | No | Documentation only | None |
| 3.5 | Security guidance | Yes | No | Documentation only | None |
| 3.6 | Operational playbook | Yes | No | Documentation only | None |

**Phase 3 Summary**: 6/6 SDK-ONLY

---

### Phase 4: Example Applications

| # | Component | SDK-only | Core Change | Rationale | Risks |
|---|-----------|----------|-------------|-----------|-------|
| 4.1 | CLI reference app | Yes | No | Node.js app consuming SDK | None |
| 4.2 | Electron reference app | Yes | No | Electron app consuming SDK | Medium: packaging differences across OS |
| 4.3 | Approval UI example | Yes | No | Sample implementation of `onApprovalRequired` | None |
| 4.4 | Question UI example | Yes | No | Sample implementation of `onQuestion` | None |
| 4.5 | Progress display example | Yes | No | Sample implementation of `onEvent` | None |
| 4.6 | Error handling example | Yes | No | Sample implementation of `onError` | None |
| 4.7 | UI event wiring documentation | Yes | No | Docs only | None |

**Phase 4 Summary**: 7/7 SDK-ONLY

---

### Phase 5: Security Defaults

| # | Component | SDK-only | Core Change | Rationale | Risks |
|---|-----------|----------|-------------|-----------|-------|
| 5.1 | Tool allowlist | Yes | No | SDK checks before forwarding approval | Medium: misconfigured allowlists |
| 5.2 | Path allowlist | Yes | No | SDK validates paths in approval requests | Medium: glob pitfalls; document examples |
| 5.3 | Default deny policy | Yes | No | SDK policy: empty allowlist = callback required | None |
| 5.4 | Headless approval mode | Yes (SDK+CONFIG) | No | SDK config + `LIMERIQ_HEADLESS_APPROVALS` env | Medium: insecure configs if allowlist is broad |
| 5.5 | Approval timeout | Yes | No | SDK-side timeout on callback | Low: false negatives if callback slow |
| 5.6 | Audit logging | Yes | No | SDK logs all decisions | Low: storage/retention is host responsibility |
| 5.7 | Secret redaction | Yes | No | SDK filters sensitive patterns before logging | Medium: pattern misses; allow custom patterns |
| 5.8 | Input validation | Yes | No | SDK validates workflow, prompt, session ID | Low: false positives; provide overrides |
| 5.9 | Prompt injection detection | Yes | No | SDK scans for injection patterns (advisory) | None |

**Phase 5 Summary**: 9/9 SDK-ONLY (1 uses existing env var)

---

## Aggregate Summary

| Phase | Total Features | SDK-ONLY | SDK+CONFIG | CORE-MINOR | CORE-PROTOCOL |
|-------|----------------|----------|------------|------------|---------------|
| Phase 1: Harness Spec | 12 | 12 | 0 | 0 | 0 |
| Phase 2: SDK Wrapper | 18 | 18 | 0 | 0 | 0 |
| Phase 3: Harness Skill | 6 | 6 | 0 | 0 | 0 |
| Phase 4: Example Apps | 7 | 7 | 0 | 0 | 0 |
| Phase 5: Security | 9 | 8 | 1 | 0 | 0 |
| **TOTAL** | **52** | **51** | **1** | **0** | **0** |

**Percentage SDK-Only**: 100% (SDK+CONFIG still uses existing CLI capability)

---

## Core-Change Candidates (Future, Not Required for MVP)

These features are **NOT in MVP scope** but would benefit from core changes:

| Feature | Classification | Why Core Helps | SDK Workaround | Recommendation |
|---------|----------------|----------------|----------------|----------------|
| Version handshake on connect | CORE-MINOR | CLI could emit version in initial message | SDK calls `--version` separately | Defer: Workaround acceptable |
| Explicit checkpoint events | CORE-MINOR | CLI could emit checkpoint boundaries | SDK infers from step completions | Defer: Inference sufficient |
| Structured error codes | CORE-MINOR | CLI could emit machine-readable codes | SDK parses error messages | Defer: Message parsing works |
| Progress percentage | CORE-MINOR | CLI could report % complete | SDK calculates from step count | Defer: Calculation works |
| Session state export | CORE-MINOR | CLI could export session for persistence | SDK maintains in-memory buffer | Defer: In-memory for MVP |
| Workflow validation API | CORE-MINOR | CLI could validate without executing | SDK uses MCP validator | Defer: MCP works |
| CLI-enforced policy | CORE-MINOR | Would add defense-in-depth in CLI runtime | SDK enforces policy | Defer: SDK sufficient for MVP |

**Note**: None of these require CORE-PROTOCOL changes. All are CORE-MINOR enhancements.

---

## Risk Assessment

### Low Risk (Proceed)

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| StreamProtocol adequate | Confirmed | N/A | Audit complete: all 27+ message types reviewed |
| CLI flags adequate | Confirmed | N/A | All required flags already exist |
| SDK-side processing feasible | Confirmed | N/A | OrchestratorClient pattern proven |

### Medium Risk (Monitor)

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| CLI/SDK version skew | Medium | Medium | Version detection + compatibility warnings |
| Undocumented CLI behaviors | Low | Medium | Test against current CLI; regression tests |
| Session resume edge cases | Medium | Low | Thorough testing of resume scenarios |
| PATH mismatch across OS | Medium | Low | Document overrides; explicit cliPath option |
| Malformed protocol frames | Low | Medium | Strict parser with clear error messages |
| Error string parsing brittle | Medium | Medium | SDK error codes + resolution hints |

### Blocked Risks

| Risk | Status | Resolution |
|------|--------|------------|
| StreamProtocol changes | BLOCKED | Protocol is FROZEN; no changes without major review |
| Breaking CLI changes | BLOCKED by policy | CLI maintains backward compatibility |

---

## Decision Record

**Decision**: MVP will be 100% SDK-only with zero core CLI changes.

**Confidence**: HIGH

**Rationale**:
1. **Protocol completeness**: StreamProtocol v1.0.0 provides all 27+ message types needed
2. **Flag completeness**: CLI already accepts all required flags (`--workflow`, `--prompt`, `--model`, `--session-id`, `--output-mode`, `--stdio`)
3. **Proven pattern**: OrchestratorClient.ts (559 LOC) demonstrates viability
4. **Lower risk**: No changes to production CLI reduces deployment risk
5. **Faster delivery**: No CLI review/testing/deployment cycle needed

**Alternatives Considered**:
- Adding version handshake to CLI → Deferred (workaround sufficient)
- Adding checkpoint events to CLI → Deferred (inference sufficient)
- Adding error codes to CLI → Deferred (message parsing works)
- CLI-enforced policy → Deferred (SDK enforcement sufficient for MVP)

**Tradeoffs**:
| Approach | Pros | Cons |
|----------|------|------|
| SDK-only (chosen) | Fast delivery, no CLI changes, lower risk | More SDK complexity, duplicate validation |
| Core+SDK | Defense in depth, cleaner SDK | Slower delivery, protocol risk |

---

## Appendix A: StreamProtocol Message Types Used

| Message Type | Direction | SDK Usage |
|--------------|-----------|-----------|
| `start-workflow` | SDK → CLI | Start execution |
| `stop-workflow` | SDK → CLI | Stop execution |
| `approval-response` | SDK → CLI | Respond to approval |
| `question-response` | SDK → CLI | Respond to question |
| `reconnect` | SDK → CLI | Resume session |
| `workflow-started` | CLI → SDK | Lifecycle event |
| `workflow-completed` | CLI → SDK | Lifecycle event + outputs |
| `workflow-failed` | CLI → SDK | Error event |
| `node-update` | CLI → SDK | Step lifecycle |
| `message-batch` | CLI → SDK | Assistant messages |
| `tool-use` | CLI → SDK | Tool invocation |
| `tool-result` | CLI → SDK | Tool completion |
| `approval-request` | CLI → SDK | Approval callback trigger |
| `question-request` | CLI → SDK | Question callback trigger |
| `session-update` | CLI → SDK | Session state |
| `progress` | CLI → SDK | Progress indication |
| `debug` | CLI → SDK | Debug information |

---

## Synthesis Notes

This canonical document synthesizes drafts from Opus and GPT parallel branches:

**From Opus Branch**:
- 4-level classification framework (SDK-ONLY, SDK+CONFIG, CORE-MINOR, CORE-PROTOCOL)
- Comprehensive risk assessment with mitigation strategies
- 48 features analyzed at granular level
- StreamProtocol message type appendix
- Detailed assessment method

**From GPT Branch**:
- Future core-change candidates section with SDK workarounds
- Explicit SDK workaround column in feature matrix
- Risk mitigation column format
- Compact summary tables

**Conflicts Resolved**:
| Conflict | Opus Approach | GPT Approach | Resolution |
|----------|---------------|--------------|------------|
| Feature granularity | 48 items | 31 items | Used Opus's granular breakdown (52 total after merge) |
| Classification levels | 4-level | 2-level | Used Opus's 4-level (more precise for planning) |
| Risk format | Detailed tables | Inline risks | Merged: detailed tables + inline mitigation |

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 2.0.0 | SDK/Core Synthesis | Canonical synthesis from Opus and GPT parallel drafts |
| 2026-01-16 | 1.0.0 | Plan Review Synthesis | Initial creation per review findings |
