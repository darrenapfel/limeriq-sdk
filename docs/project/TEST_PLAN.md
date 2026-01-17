# Test Plan: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Overview

This test plan defines the testing strategy for the limerIQ Embedded SDK, covering unit, integration, end-to-end (E2E), manual, and UX testing. It establishes quality gates, identifies edge cases, and specifies test data and environment requirements.

## Scope

Covers the Node.js/TypeScript SDK (`@limeriq/sdk`), stdio StreamProtocol integration, session handling, security defaults/approvals, and reference CLI/Electron apps. Focuses on SDK-only implementation with minimal core changes.

---

## Test Policy

### E2E Testing Requirements

**E2E tests are REQUIRED by default** unless explicitly skipped with documented justification.

| Policy | Requirement |
|--------|-------------|
| Default E2E | **REQUIRED** for all user-facing features |
| Skip E2E | Must be documented in TEST_PLAN.md with rationale |
| E2E Coverage | All P0 user stories must have E2E coverage |

### E2E Test Commands

```bash
# Run all E2E tests
npm run test:e2e

# Run E2E with Playwright (Electron tests)
npx playwright test

# Run E2E scenarios only
npm run test:e2e:scenarios

# Run CLI reference app E2E
npm run test:e2e:cli

# Run Electron reference app E2E
npm run test:e2e:electron
```

### E2E Prerequisites

Before running E2E tests, ensure:

1. **limerIQ CLI installed**: `limeriq --version` returns valid version
2. **Test workflows exist**: `tests/fixtures/workflows/` populated
3. **Node.js 22.5+**: Built-in SQLite available
4. **Playwright browsers**: For Electron tests - `npx playwright install`
5. **Environment variables**:
   - `LIMERIQ_CLI_PATH` (optional, defaults to PATH resolution)
   - `LIMERIQ_TEST_TIMEOUT` (optional, defaults to 60000ms)

### E2E Skip Justification

If E2E tests are skipped for a feature, document here:

| Feature | Skip Reason | Approval |
|---------|-------------|----------|
| (none currently) | - | - |

### Test Policy Decisions

- **DEC-011**: E2E testing is required by default unless explicitly opted out
- **DEC-012**: Prerequisites must be verified before build workflow starts

---

## Test Strategy

- **Test-first**: Tests written against acceptance criteria in `ACCEPTANCE_TESTS.md`
- **Layered validation**: Unit → Integration → E2E → Manual/UX
- **Security-first**: Defaults validated in automation and manual review
- **Traceability**: Every test linked to user story ID

---

## Test Coverage Matrix

### Coverage by Component

| Component | Unit | Integration | E2E | Manual | UX |
|-----------|------|-------------|-----|--------|-----|
| LimeriqClient | 85% | 75% | 60% | 10% | - |
| Event System | 90% | 85% | 70% | - | - |
| Approval Flow | 75% | 90% | 80% | 20% | 30% |
| Question Flow | 75% | 90% | 80% | 20% | 30% |
| Session Management | 85% | 80% | 65% | 10% | - |
| Security Defaults | 95% | 90% | 75% | 30% | - |
| CLI Reference App | 30% | 60% | 90% | 40% | 50% |
| Electron Reference App | 20% | 50% | 85% | 60% | 70% |
| TypeScript Types | 100% | - | - | - | - |
| Error Handling | 90% | 85% | 65% | 20% | - |

### Coverage by User Story

| User Story | Unit Tests | Integration Tests | E2E Tests | Manual Tests |
|------------|------------|-------------------|-----------|--------------|
| US-001 | client-001 to client-003 | cli-int-001, cli-int-005 | scenario-001 | - |
| US-002 | client-004 to client-008 | cli-int-002, cli-int-003 | scenario-001, scenario-002 | - |
| US-003 | parser-001 to parser-008 | event-int-001 to event-int-004 | scenario-002 | - |
| US-004 | approval-001 to approval-006 | approval-int-001 to approval-int-005 | scenario-003 | Manual-001 |
| US-005 | question-001 to question-004 | question-int-001 to question-int-004 | scenario-004 | Manual-002 |
| US-006 | session-001 to session-006 | session-int-001 to session-int-004 | scenario-005 | Manual-003 |
| US-007 | security-001 to security-006 | security-int-001 to security-int-004 | - | Manual-004 |
| US-008 | - | - | e2e-cli-001 to e2e-cli-005 | Manual-005 |
| US-009 | - | - | e2e-electron-001 to e2e-electron-006 | Manual-006 |
| US-010 | compat-001 to compat-003 | compat-int-001 | - | - |
| US-011 | error-001 to error-005 | error-int-001 to error-int-003 | - | Manual-007 |
| US-012 | types-001 to types-004 | - | - | Manual-008 |
| US-013 | debug-001 to debug-004 | debug-int-001 | - | Manual-009 |
| US-014 | options-001 to options-004 | options-int-001 to options-int-003 | - | - |
| US-015 | - | - | - | Manual-010 |

---

## Unit Tests

### Scope
Unit tests validate individual SDK components in isolation with mocked dependencies.

### Test Suites

#### Suite: LimeriqClient
**File**: `tests/unit/client.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| client-001 | Constructor validates CLI path exists | P0 |
| client-002 | Constructor falls back to PATH resolution | P0 |
| client-003 | Constructor throws on missing CLI with actionable error | P0 |
| client-004 | runWorkflow returns sessionId and handle synchronously | P0 |
| client-005 | runWorkflow validates workflow file exists before spawn | P0 |
| client-006 | stop() terminates CLI process | P0 |
| client-007 | cancel() sends abort signal | P0 |
| client-008 | Event emitter fires correctly | P0 |

#### Suite: EventParser
**File**: `tests/unit/event-parser.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| parser-001 | Parses workflow-started event | P0 |
| parser-002 | Parses step-started event with metadata | P0 |
| parser-003 | Parses step-completed event with timing | P0 |
| parser-004 | Parses workflow-completed with outputs | P0 |
| parser-005 | Parses approval-required event | P0 |
| parser-006 | Parses question event | P0 |
| parser-007 | Handles malformed JSON gracefully | P1 |
| parser-008 | Assigns monotonic sequence numbers | P0 |

#### Suite: SecurityPolicy
**File**: `tests/unit/security.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| security-001 | Default allowlist is empty | P0 |
| security-002 | Headless disabled by default | P0 |
| security-003 | Allowlist accepts configured tools | P0 |
| security-004 | Non-allowlisted tools require approval | P0 |
| security-005 | Headless requires explicit opt-in | P0 |
| security-006 | Audit log captures decisions | P0 |

#### Suite: SessionManager
**File**: `tests/unit/session.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| session-001 | Creates new session with UUID | P0 |
| session-002 | Stores session state | P0 |
| session-003 | Retrieves session by ID | P0 |
| session-004 | Returns null for unknown session | P0 |
| session-005 | Resume restores checkpoint | P0 |
| session-006 | Cleans up expired sessions | P2 |

#### Suite: ApprovalHandler
**File**: `tests/unit/approval.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| approval-001 | Callback invoked with tool details | P0 |
| approval-002 | Approval response format correct | P0 |
| approval-003 | Denial includes reason field | P0 |
| approval-004 | Request ID is unique per request | P0 |
| approval-005 | Timeout handling configurable | P1 |
| approval-006 | Audit log format correct | P0 |

#### Suite: QuestionHandler
**File**: `tests/unit/question.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| question-001 | Callback invoked with prompt and context | P0 |
| question-002 | Response format correct | P0 |
| question-003 | Multi-turn context preserved | P0 |
| question-004 | Question ID is unique | P0 |

#### Suite: TypeScript Types
**File**: `tests/unit/types.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| types-001 | Public API has no `any` types | P1 |
| types-002 | Event payloads are fully typed | P1 |
| types-003 | Options objects have typed properties | P1 |
| types-004 | Callbacks have correct signatures | P1 |

#### Suite: Compatibility
**File**: `tests/unit/compatibility.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| compat-001 | Version parsing works | P1 |
| compat-002 | Compatibility check logic correct | P1 |
| compat-003 | Warning message format correct | P1 |

#### Suite: DebugLogging
**File**: `tests/unit/debug.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| debug-001 | Debug mode toggleable via option | P1 |
| debug-002 | Debug mode toggleable via env var | P1 |
| debug-003 | Sensitive fields redacted | P1 |
| debug-004 | Timestamps included | P1 |

#### Suite: ErrorHandling
**File**: `tests/unit/error.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| error-001 | Spawn errors include path | P1 |
| error-002 | Protocol errors include message type | P1 |
| error-003 | Errors don't leak secrets | P1 |
| error-004 | Resolution hints included | P1 |
| error-005 | Error codes are consistent | P1 |

#### Suite: RuntimeOptions
**File**: `tests/unit/options.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| options-001 | cwd validation works | P2 |
| options-002 | model override format correct | P2 |
| options-003 | env vars merged correctly | P2 |
| options-004 | Invalid options rejected | P2 |

### Unit Test Tools
- **Framework**: Vitest (preferred) or Jest
- **Mocking**: `vi.mock()` for CLI spawn and filesystem
- **Assertions**: expect-based with custom matchers
- **Coverage**: Istanbul/c8 with 80% target

---

## Integration Tests

### Scope
Integration tests validate SDK components working together with real CLI subprocess.

### Test Suites

#### Suite: CLI Integration
**File**: `tests/integration/cli.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| cli-int-001 | SDK spawns real CLI process | P0 |
| cli-int-002 | Stdin/stdout communication works | P0 |
| cli-int-003 | StreamProtocol messages parsed correctly | P0 |
| cli-int-004 | Process cleanup on stop/cancel | P0 |
| cli-int-005 | Exit code handling | P1 |

#### Suite: Event Flow
**File**: `tests/integration/events.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| event-int-001 | Events flow from CLI to SDK callbacks | P0 |
| event-int-002 | Event ordering preserved across burst | P0 |
| event-int-003 | High-volume event handling (100+ events) | P1 |
| event-int-004 | Backpressure handling | P2 |

#### Suite: Approval Flow
**File**: `tests/integration/approval.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| approval-int-001 | Approval request triggers callback | P0 |
| approval-int-002 | Approval response continues workflow | P0 |
| approval-int-003 | Denial response stops tool with reason | P0 |
| approval-int-004 | Multiple approvals in sequence | P0 |
| approval-int-005 | Timeout handling | P1 |

#### Suite: Question Flow
**File**: `tests/integration/question.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| question-int-001 | Question triggers callback | P0 |
| question-int-002 | Response continues workflow | P0 |
| question-int-003 | Multi-turn conversation | P0 |
| question-int-004 | Context preservation across turns | P0 |

#### Suite: Session Resume
**File**: `tests/integration/session.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| session-int-001 | Session persists across restarts | P0 |
| session-int-002 | Resume from checkpoint | P0 |
| session-int-003 | Event replay on resume | P0 |
| session-int-004 | Invalid session handling | P0 |

#### Suite: Security Integration
**File**: `tests/integration/security.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| security-int-001 | Default mode requires approval | P0 |
| security-int-002 | Allowlist auto-approves | P0 |
| security-int-003 | Headless opt-in works | P0 |
| security-int-004 | Audit log written | P0 |

#### Suite: Compatibility Integration
**File**: `tests/integration/compatibility.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| compat-int-001 | Version mismatch warning emitted | P1 |

#### Suite: Debug Integration
**File**: `tests/integration/debug.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| debug-int-001 | Protocol traffic logged correctly | P1 |

#### Suite: Error Integration
**File**: `tests/integration/error.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| error-int-001 | Spawn failure error format | P1 |
| error-int-002 | Protocol error format | P1 |
| error-int-003 | Recovery from error | P1 |

#### Suite: Options Integration
**File**: `tests/integration/options.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| options-int-001 | cwd passed to CLI | P2 |
| options-int-002 | model override passed | P2 |
| options-int-003 | env vars propagated | P2 |

### Integration Test Tools
- **Framework**: Vitest or Jest
- **CLI**: Real limeriq CLI binary
- **Workflows**: Test workflow files in `tests/fixtures/workflows/`
- **Timeout**: 60s per test (workflow execution)

---

## End-to-End Tests

### Scope
E2E tests validate complete workflows through SDK in realistic scenarios.

### Test Suites

#### Suite: CLI Reference App
**File**: `tests/e2e/cli-app.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| e2e-cli-001 | Install and start CLI app | P1 |
| e2e-cli-002 | Run simple workflow | P1 |
| e2e-cli-003 | Handle approval prompt | P1 |
| e2e-cli-004 | Handle question prompt | P1 |
| e2e-cli-005 | Workflow completion with output | P1 |

#### Suite: Electron Reference App
**File**: `tests/e2e/electron-app.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| e2e-electron-001 | Launch Electron app | P1 |
| e2e-electron-002 | Start workflow from UI | P1 |
| e2e-electron-003 | Display streaming events | P1 |
| e2e-electron-004 | Approval dialog interaction | P1 |
| e2e-electron-005 | Question dialog interaction | P1 |
| e2e-electron-006 | Workflow completion display | P1 |

#### Suite: Real Workflow Scenarios
**File**: `tests/e2e/scenarios.test.ts`

| Test ID | Description | Priority |
|---------|-------------|----------|
| scenario-001 | Simple single-step workflow | P0 |
| scenario-002 | Multi-step workflow (3+ steps) | P0 |
| scenario-003 | Workflow with tool approval | P0 |
| scenario-004 | Workflow with interactive step | P0 |
| scenario-005 | Workflow with session resume | P0 |
| scenario-006 | Workflow with intentional error | P1 |

### E2E Test Tools
- **Framework**: Playwright (Electron), Vitest (CLI)
- **Fixtures**: Real workflow YAML files
- **Timeout**: 120s per test
- **CI**: GitHub Actions with Electron support

---

## Manual Tests

### Scope
Manual tests validate UX, edge cases, and scenarios difficult to automate.

### Test Cases

| ID | Category | Description | User Story |
|----|----------|-------------|------------|
| Manual-001 | Approval UX | Verify approval dialog is clear and actionable | US-004 |
| Manual-002 | Question UX | Verify question prompt displays context clearly | US-005 |
| Manual-003 | Resume UX | Verify resume behavior feels seamless to user | US-006 |
| Manual-004 | Security UX | Verify security warnings are visible and understandable | US-007 |
| Manual-005 | CLI App UX | Verify CLI app is intuitive for new users | US-008 |
| Manual-006 | Electron App UX | Verify Electron app UI is responsive and clear | US-009 |
| Manual-007 | Error UX | Verify error messages guide user to resolution | US-011 |
| Manual-008 | TypeScript DX | Verify IDE autocomplete works as expected | US-012 |
| Manual-009 | Debug UX | Verify debug output is readable and useful | US-013 |
| Manual-010 | Docs UX | Verify docs enable self-service integration | US-015 |

### Manual Test Protocol
1. **Tester**: Developer unfamiliar with SDK (fresh perspective)
2. **Environment**: Clean machine with Node.js 22.5+
3. **Duration**: 30 minutes per test case
4. **Output**: Pass/Fail + notes on friction points

---

## UX Tests

### Scope
UX tests validate user experience quality for interactive flows.

### Test Cases

| ID | Flow | Criteria | Priority |
|----|------|----------|----------|
| UX-001 | Approval dialog | Clear tool name, params, rationale visible | P0 |
| UX-002 | Approval dialog | Approve/Deny buttons prominent and labeled | P0 |
| UX-003 | Question dialog | Question text readable and formatted | P0 |
| UX-004 | Question dialog | Input field accepts multiline text | P1 |
| UX-005 | Event stream | Progress updates feel real-time (<100ms latency) | P0 |
| UX-006 | Event stream | Long outputs don't freeze UI | P1 |
| UX-007 | Error display | Errors don't crash app | P0 |
| UX-008 | Error display | Error messages are actionable | P0 |
| UX-009 | Electron app | Window resize doesn't break layout | P1 |
| UX-010 | Electron app | Dark/light mode support | P2 |

---

## Quality Gates

### MVP Quality Gate (4-6 weeks)
| Metric | Target | Blocking |
|--------|--------|----------|
| P0 Unit Tests | 100% pass | Yes |
| P0 Integration Tests | 100% pass | Yes |
| P0 E2E Scenarios | 100% pass | Yes |
| Code Coverage (unit) | ≥70% | Yes |
| TypeScript strict mode | 0 errors | Yes |
| Security tests | 100% pass | Yes |
| P0 Acceptance Tests | 100% pass (13 tests) | Yes |
| Lint | 0 errors | Yes |
| `tsc --noEmit` | 0 errors | Yes |

### Production Quality Gate
| Metric | Target | Blocking |
|--------|--------|----------|
| All Unit Tests | 100% pass | Yes |
| All Integration Tests | 100% pass | Yes |
| All E2E Tests | 100% pass | Yes |
| Code Coverage (unit) | ≥80% | Yes |
| Code Coverage (integration) | ≥60% | Yes |
| P0 + P1 Acceptance Tests | 100% pass (19 tests) | Yes |
| Manual Tests | 100% pass | Yes |
| Performance baseline | <500ms startup | No |
| Memory baseline | <100MB idle | No |
| Security audit | Pass | Yes |

### Release Quality Gate
| Metric | Target | Blocking |
|--------|--------|----------|
| All tests | 100% pass | Yes |
| Code Coverage (overall) | ≥75% | Yes |
| All Acceptance Tests | 100% pass (21 tests) | Yes |
| UX Tests | ≥90% pass | No |
| Documentation review | Complete | Yes |

---

## Edge Cases

### CLI Subprocess Edge Cases
| ID | Case | Expected Behavior | Test Level |
|----|------|-------------------|------------|
| EC-001 | CLI binary not executable | Clear error with chmod hint | Unit |
| EC-002 | CLI exits immediately (code 1) | Error with exit code and stderr | Integration |
| EC-003 | CLI hangs indefinitely | Timeout + cleanup | Integration |
| EC-004 | CLI crashes mid-workflow | Error event + state preservation | E2E |
| EC-005 | Multiple concurrent workflows | Each gets isolated process | Integration |

### Event Stream Edge Cases
| ID | Case | Expected Behavior | Test Level |
|----|------|-------------------|------------|
| EC-006 | Malformed JSON from CLI | Parse error, workflow continues or errors gracefully | Unit |
| EC-007 | Very large event payload (>1MB) | Handled without memory spike | Integration |
| EC-008 | Events arrive out of order | Reordering by sequence or warning | Unit |
| EC-009 | Duplicate events | Deduplication by sequence ID | Unit |
| EC-010 | Missing sequence numbers | Warning logged, continue | Unit |

### Approval/Question Edge Cases
| ID | Case | Expected Behavior | Test Level |
|----|------|-------------------|------------|
| EC-011 | Approval timeout (no response) | Configurable: deny by default or retry | Integration |
| EC-012 | Question timeout | Configurable behavior | Integration |
| EC-013 | Approval while workflow paused | Queued for resume | Integration |
| EC-014 | Multiple pending approvals | Queue with FIFO order | Integration |
| EC-015 | Empty question text | Handled gracefully, log warning | Unit |

### Session Edge Cases
| ID | Case | Expected Behavior | Test Level |
|----|------|-------------------|------------|
| EC-016 | Resume non-existent session | Clear error with session ID | Unit |
| EC-017 | Resume already-completed session | Warning + no-op or error | Integration |
| EC-018 | Resume corrupted session file | Error with recovery hint | Integration |
| EC-019 | Session file locked | Retry or error | Integration |
| EC-020 | Concurrent resume attempts | One succeeds, others error | Integration |

### Security Edge Cases
| ID | Case | Expected Behavior | Test Level |
|----|------|-------------------|------------|
| EC-021 | Headless flag without allowlist | Warning logged | Unit |
| EC-022 | Allowlist with unknown tool name | Ignored with warning | Unit |
| EC-023 | Approval callback throws | Treated as denial | Integration |
| EC-024 | Audit log write failure | Warning, continue workflow | Integration |
| EC-025 | Malicious tool params in logs | Sanitized/truncated | Unit |

---

## Test Data and Setup

### Test Fixtures

#### Workflow Files
**Location**: `tests/fixtures/workflows/`

| File | Purpose | Steps | Edge Cases |
|------|---------|-------|------------|
| `simple.yaml` | Basic single-step | 1 task | - |
| `multi-step.yaml` | Multiple steps | 3 tasks | - |
| `approval-required.yaml` | Tool approval flow | 1 task + Write tool | EC-011, EC-013, EC-014 |
| `interactive.yaml` | Question flow | 1 interactive | EC-015 |
| `multi-turn.yaml` | Multi-turn questions | 1 interactive (3 turns) | - |
| `error.yaml` | Intentional error | 1 failing task | EC-002, EC-004 |
| `long-running.yaml` | Timeout testing | 1 slow task (30s+) | EC-003 |
| `outputs.yaml` | Output variables | 1 task + OUTPUT | - |
| `large-output.yaml` | Large payload | 1 task + 2MB output | EC-007 |

#### Mock CLI Binary
**Location**: `tests/fixtures/mock-cli/`

| Script | Purpose |
|--------|---------|
| `mock-cli.js` | Simulates CLI for unit tests |
| `slow-cli.js` | Simulates slow/hanging CLI |
| `crash-cli.js` | Simulates crash scenarios |
| `malformed-cli.js` | Outputs malformed JSON |
| `old-version-cli.js` | Simulates older CLI version |

### Environment Setup

#### Local Development
```bash
# Install dependencies
npm install

# Build SDK
npm run build

# Run unit tests
npm run test:unit

# Run integration tests (requires real CLI)
npm run test:integration

# Run E2E tests
npm run test:e2e

# Run all tests
npm test
```

#### CI Environment (GitHub Actions)
```yaml
# Requirements
- Node.js 22.5+
- limeriq CLI installed globally
- Playwright browsers (for Electron tests)
- macOS/Linux runners (Windows optional)
```

#### Test Environment Variables
```bash
# Required
LIMERIQ_CLI_PATH=/path/to/limeriq        # CLI binary location
LIMERIQ_TEST_TIMEOUT=60000               # Test timeout (ms)

# Optional
LIMERIQ_DEBUG=true                        # Enable debug logging
LIMERIQ_TEST_SKIP_E2E=true               # Skip E2E in quick runs
LIMERIQ_TEST_SKIP_ELECTRON=true          # Skip Electron tests
```

### Test Data Cleanup
- Each test creates isolated temp directory
- Cleanup runs in `afterEach` hooks
- Session files cleaned after each test
- No persistent state between tests

---

## Test Schedule

### MVP Phase (Weeks 1-6)
| Week | Focus | Tests |
|------|-------|-------|
| 1-2 | Core SDK | Unit tests for client, parser, security |
| 3-4 | Integration | CLI spawn, event flow, approvals |
| 4-5 | Sessions + Security | Session management, security policy |
| 5-6 | E2E | Scenario tests, reference apps |

### Production Phase (Weeks 7-12)
| Week | Focus | Tests |
|------|-------|-------|
| 7-8 | Edge cases | All EC-* tests |
| 9-10 | Performance | Baseline measurements |
| 11-12 | Manual/UX | Manual test execution |

### Continuous Testing
- Unit tests: Every commit (CI)
- Integration tests: Every PR (CI)
- E2E tests: Daily (CI)
- Manual tests: Each release candidate

---

## Risk-Based Testing Priority

| Risk Area | Impact | Tests | Priority |
|-----------|--------|-------|----------|
| Security misconfiguration | Critical | security-*, EC-021-025, AT-012 | P0 |
| Approval bypass | Critical | approval-*, AT-007, AT-008 | P0 |
| Session data loss | High | session-*, EC-016-020, AT-010, AT-011 | P0 |
| CLI spawn failure | High | cli-int-*, EC-001-005, AT-001, AT-002 | P0 |
| Event ordering/loss | Medium | event-int-*, EC-006-010, AT-005, AT-006 | P1 |
| UX friction | Medium | Manual-*, UX-* | P1 |
| Performance degradation | Low | Performance baselines | P2 |

---

## Test Reporting

- Store test results with timestamps and CLI version under `docs/workflow-executions/` when running in automation
- Record failed acceptance tests with blocking severity and link to related user story
- Generate coverage reports with Istanbul/c8
- Track test metrics over time for regression detection

---

## Summary

| Category | Count | Priority |
|----------|-------|----------|
| Unit Test Cases | 45 | P0-P2 |
| Integration Test Cases | 30 | P0-P2 |
| E2E Test Cases | 17 | P0-P1 |
| Manual Test Cases | 10 | P1-P2 |
| UX Test Cases | 10 | P0-P2 |
| Edge Cases | 25 | P0-P2 |
| **Total** | **137** | - |

**MVP Gate**: ~75 tests must pass
**Production Gate**: ~120 tests must pass
**Release Gate**: All 137 tests should pass

---

## Review Adjustments (2026-01-16)

- Confirmed security test coverage is adequate per PLAN_GAPS.md Section 3.1
- Confirmed integration test coverage is adequate per PLAN_GAPS.md Section 3.2
- Note: UX tests (Section 3.4) lack measurable criteria - acceptable as manual qualitative assessment
- Note: Edge cases (Section 3.3) not traced to user stories - can resolve during implementation
- Added Playwright to DEPENDENCIES.md for E2E test automation
