# Acceptance Tests: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Overview

This document defines acceptance tests for the limerIQ Embedded SDK. Each test is tied to a user story ID from `USER_STORIES.md` and validates specific acceptance criteria. Tests are organized by priority (P0/P1/P2) and epic.

## Test Index

| Test ID | User Story | Priority | Epic | Title |
|---------|------------|----------|------|-------|
| AT-001 | US-001 | P0 | Core SDK | CLI binary path configuration and validation |
| AT-002 | US-001 | P0 | Core SDK | CLI resolution from system PATH |
| AT-003 | US-002 | P0 | Core SDK | Workflow start with sessionId return |
| AT-004 | US-002 | P0 | Core SDK | Invalid workflow path handling |
| AT-005 | US-003 | P0 | Lifecycle | Streaming event delivery and ordering |
| AT-006 | US-003 | P0 | Lifecycle | Step event metadata and timing |
| AT-007 | US-004 | P0 | Security | Tool approval request handling |
| AT-008 | US-004 | P0 | Security | Approval denial with reason propagation |
| AT-009 | US-005 | P0 | Interactive | AI question callback and response flow |
| AT-010 | US-006 | P0 | Sessions | Session resume from sessionId |
| AT-011 | US-006 | P0 | Sessions | Event replay after resume |
| AT-012 | US-007 | P0 | Security | Locked-down security defaults |
| AT-013 | US-002, US-003 | P0 | Lifecycle | Workflow completion with outputs |
| AT-014 | US-008 | P1 | Example Apps | CLI reference app end-to-end |
| AT-015 | US-009 | P1 | Example Apps | Electron reference app end-to-end |
| AT-016 | US-010 | P1 | Compatibility | SDK/CLI version compatibility check |
| AT-017 | US-011 | P1 | Diagnostics | Clear error messages for failures |
| AT-018 | US-012 | P1 | DX | TypeScript type coverage |
| AT-019 | US-013 | P1 | Diagnostics | Debug logging enablement |
| AT-020 | US-014 | P2 | Config | Runtime options (cwd/model/env) |
| AT-021 | US-015 | P2 | Docs | Documentation completeness |

---

## P0 Acceptance Tests (Must Pass for MVP)

### AT-001: CLI Binary Path Configuration and Validation
**User Story**: US-001 (Configure CLI binary path)
**Priority**: P0

**Preconditions**:
- limeriq CLI installed at a known path
- SDK package installed

**Test Steps**:
1. Initialize SDK with explicit `cliPath` pointing to valid binary
2. Verify SDK validates the binary exists before any workflow run
3. Initialize SDK with invalid `cliPath` (non-existent file)
4. Verify SDK returns error: "CLI binary not found at {path}"

**Expected Results**:
- Valid path: SDK initializes successfully, binary validated before spawn
- Invalid path: Clear error returned before spawn attempt

**Pass Criteria**: Both scenarios behave as specified with actionable error messages

---

### AT-002: CLI Resolution from System PATH
**User Story**: US-001 (Configure CLI binary path)
**Priority**: P0

**Preconditions**:
- limeriq CLI available (or not) in system PATH
- SDK package installed

**Test Steps**:
1. Initialize SDK without `cliPath` option
2. Verify SDK resolves CLI from system PATH
3. Remove CLI from PATH (mock environment)
4. Verify SDK returns actionable error with resolution hints

**Expected Results**:
- PATH available: CLI discovered automatically
- PATH unavailable: Error with "install limeriq CLI" guidance and download link

**Pass Criteria**: PATH resolution works; missing CLI produces actionable error

---

### AT-003: Workflow Start with SessionId Return
**User Story**: US-002 (Start a workflow and receive sessionId)
**Priority**: P0

**Preconditions**:
- SDK initialized with valid CLI path
- Sample workflow file exists

**Test Steps**:
1. Call `runWorkflow({ workflow: 'sample.yaml', prompt: 'Hello' })`
2. Verify method returns `{ sessionId, handle }` immediately (synchronously)
3. Verify `sessionId` is a valid UUID or unique identifier
4. Verify `handle` has `stop()` and `cancel()` methods
5. Subscribe to events and verify `workflow-started` is first event

**Expected Results**:
- `sessionId` returned synchronously before workflow execution begins
- `handle.stop()` and `handle.cancel()` are callable functions
- `workflow-started` emitted before any step events

**Pass Criteria**: SessionId returned, handle functional, event order correct

---

### AT-004: Invalid Workflow Path Handling
**User Story**: US-002 (Start a workflow and receive sessionId)
**Priority**: P0

**Preconditions**:
- SDK initialized with valid CLI path

**Test Steps**:
1. Call `runWorkflow()` with non-existent workflow path
2. Verify error returned before CLI spawn attempt
3. Call `runWorkflow()` with invalid YAML syntax file
4. Verify error includes parse details

**Expected Results**:
- Non-existent file: Error with "workflow file not found: {path}"
- Invalid YAML: Error with validation/parse details

**Pass Criteria**: Invalid paths fail fast with clear errors

---

### AT-005: Streaming Event Delivery and Ordering
**User Story**: US-003 (Receive streaming lifecycle events)
**Priority**: P0

**Preconditions**:
- SDK initialized
- Multi-step workflow available

**Test Steps**:
1. Start a 3-step workflow
2. Collect all events with timestamps
3. Verify events include: `workflow-started`, `step-started` (x3), `step-completed` (x3), `workflow-completed`
4. Verify each event has `sessionId` field matching original sessionId
5. Verify events have monotonic `sequence` numbers (strictly increasing)

**Expected Results**:
- Events arrive in logical order (started before completed)
- Sequence numbers are strictly increasing with no gaps
- All events reference correct sessionId

**Pass Criteria**: All events delivered in order with required metadata

---

### AT-006: Step Event Metadata and Timing
**User Story**: US-003 (Receive streaming lifecycle events)
**Priority**: P0

**Preconditions**:
- SDK initialized
- Workflow with identifiable steps

**Test Steps**:
1. Start workflow with named steps
2. Capture `step-started` and `step-completed` events
3. Verify events include `stepId` matching workflow definition
4. Verify timing metadata present (startTime, endTime, duration)
5. Verify completion event includes step output when available

**Expected Results**:
- Step events have correct `stepId`
- Timing metadata is accurate and parseable
- Output payloads included when steps produce output

**Pass Criteria**: Step metadata complete and accurate

---

### AT-007: Tool Approval Request Handling
**User Story**: US-004 (Handle tool approval requests)
**Priority**: P0

**Preconditions**:
- SDK initialized with `onApprovalRequired` callback
- Workflow that triggers tool approval (e.g., file write)

**Test Steps**:
1. Start workflow that requires tool approval
2. Verify `onApprovalRequired` callback invoked
3. Verify callback receives `{ tool, params, rationale, requestId }`
4. Call `approve(requestId)` and verify workflow continues
5. Verify approval is logged/audited

**Expected Results**:
- Callback invoked with tool details including rationale
- Approval continues workflow execution
- Approval decision is auditable

**Pass Criteria**: Approval flow works end-to-end

---

### AT-008: Approval Denial with Reason Propagation
**User Story**: US-004 (Handle tool approval requests)
**Priority**: P0

**Preconditions**:
- SDK initialized with approval callback
- Workflow requiring tool approval

**Test Steps**:
1. Start workflow requiring approval
2. Call `deny(requestId, 'Policy violation: unauthorized file access')`
3. Verify denial reason appears in workflow logs/events
4. Verify workflow handles denial gracefully (error event or skip)
5. Verify security audit log captures denial event with reason

**Expected Results**:
- Denial stops tool execution
- Denial reason propagated to workflow and visible in logs
- Audit log records denial with reason and timestamp

**Pass Criteria**: Denial reasons are logged, auditable, and workflow handles gracefully

---

### AT-009: AI Question Callback and Response Flow
**User Story**: US-005 (Respond to AI questions)
**Priority**: P0

**Preconditions**:
- SDK initialized with `onQuestion` callback
- Workflow with interactive step that asks questions

**Test Steps**:
1. Start workflow with interactive step
2. Verify `onQuestion` callback invoked with `{ prompt, context, questionId }`
3. Call `respond(questionId, 'My answer')`
4. Verify workflow continues with provided answer
5. Trigger multi-turn question flow (3+ turns)
6. Verify each question callback maintains conversation context

**Expected Results**:
- Questions trigger callback with prompt text and context
- Responses continue workflow execution
- Multi-turn flows preserve conversation context across turns

**Pass Criteria**: Question/response flow works for single and multi-turn scenarios

---

### AT-010: Session Resume from SessionId
**User Story**: US-006 (Resume workflows by sessionId)
**Priority**: P0

**Preconditions**:
- Previous workflow session that was interrupted
- SessionId from interrupted session

**Test Steps**:
1. Start a workflow and capture sessionId
2. Force interruption (stop/crash simulation) mid-execution
3. Call `resumeSession(sessionId)`
4. Verify workflow continues from last checkpoint
5. Verify new events continue from where interrupted

**Expected Results**:
- Valid session resumes from checkpoint
- Workflow continues execution without restart

**Pass Criteria**: Resume continues from checkpoint

---

### AT-011: Event Replay After Resume
**User Story**: US-006 (Resume workflows by sessionId)
**Priority**: P0

**Preconditions**:
- Interrupted session with events already emitted
- SessionId from interrupted session

**Test Steps**:
1. Start workflow, receive 3 events, force interrupt
2. Resume session
3. Verify previously emitted events are replayed on resume
4. Verify new events continue with correct sequence numbers
5. Verify no duplicate events in combined stream
6. Call `resumeSession('invalid-uuid-12345')`
7. Verify clear error: "Session not found: {id}"

**Expected Results**:
- Replay delivers missed events in order
- Sequence numbers remain consistent (no gaps, no duplicates)
- Invalid session ID returns descriptive error

**Pass Criteria**: Resume + replay produces complete, ordered event stream

---

### AT-012: Locked-Down Security Defaults
**User Story**: US-007 (Use locked-down defaults with allowlists)
**Priority**: P0

**Preconditions**:
- SDK initialized with default configuration (no security overrides)
- Workflow that requires tool approvals

**Test Steps**:
1. Initialize SDK with no security configuration
2. Start workflow requiring tool approval
3. Verify approval callback is invoked (not auto-approved)
4. Verify `allowlist` defaults to empty array
5. Configure explicit allowlist `['Read', 'Glob']`
6. Verify allowlisted tools proceed without callback
7. Verify non-allowlisted tools still require approval
8. Attempt to enable headless mode without explicit flag
9. Verify headless requires `headlessApprovals: true` explicit opt-in

**Expected Results**:
- Default: all tools require approval (secure by default)
- Allowlist: only explicitly listed tools auto-approve
- Headless: requires explicit opt-in, disabled by default

**Pass Criteria**: Security defaults are restrictive, opt-in only

---

### AT-013: Workflow Completion with Outputs
**User Story**: US-002, US-003
**Priority**: P0

**Preconditions**:
- Workflow that produces output variables (OUTPUT declarations)

**Test Steps**:
1. Start workflow that sets OUTPUT variables
2. Wait for `workflow-completed` event
3. Verify event includes `outputs` object
4. Verify output variable values match workflow results
5. Verify completion event has final timing metadata

**Expected Results**:
- Completion event includes `outputs` object with declared variables
- Output values are accessible and correctly typed
- Timing metadata accurate

**Pass Criteria**: Outputs captured in completion event

---

## P1 Acceptance Tests (Required for Production)

### AT-014: CLI Reference App End-to-End
**User Story**: US-008 (Run CLI reference app)
**Priority**: P1

**Preconditions**:
- CLI reference app source available
- Sample workflow included

**Test Steps**:
1. Navigate to CLI example directory
2. Run `npm install && npm start`
3. Select sample workflow from menu
4. Observe streaming progress in terminal
5. Respond to any approval/question prompts
6. Verify workflow completes successfully with output displayed

**Expected Results**:
- App installs and starts without errors
- Streaming events render in terminal in real-time
- Prompts are interactive and functional
- Workflow completes with clear success indication

**Pass Criteria**: End-to-end CLI workflow execution works

---

### AT-015: Electron Reference App End-to-End
**User Story**: US-009 (Run Electron reference app)
**Priority**: P1

**Preconditions**:
- Electron reference app source available
- Electron toolchain installed

**Test Steps**:
1. Navigate to Electron example directory
2. Run `npm install && npm start`
3. Verify Electron window opens
4. Start workflow from UI
5. Observe streaming events in UI
6. Respond to approval dialog when prompted
7. Respond to question dialog when prompted
8. Verify workflow completes with results displayed in UI
9. Verify documentation explains IPC wiring pattern

**Expected Results**:
- Electron app launches without errors
- UI displays real-time events
- Dialogs for approvals/questions work bidirectionally
- Completion shown in UI with outputs
- Docs describe event-to-UI wiring and IPC boundaries

**Pass Criteria**: End-to-end Electron workflow execution with documented UI wiring

---

### AT-016: SDK/CLI Version Compatibility Check
**User Story**: US-010 (SDK/CLI compatibility checks)
**Priority**: P1

**Preconditions**:
- SDK and CLI with known versions

**Test Steps**:
1. Initialize SDK with compatible CLI version
2. Verify no warning emitted
3. Initialize SDK with incompatible CLI version (mocked older/newer)
4. Verify warning: "SDK v{x} may not be compatible with CLI v{y}. Supported: {range}"
5. Verify workflow still attempts to run (warning, not blocking)
6. Verify documentation specifies supported version ranges

**Expected Results**:
- Compatible: silent success
- Incompatible: warning emitted with supported range info, execution proceeds
- Docs specify supported ranges and override options

**Pass Criteria**: Version check warns but doesn't block by default

---

### AT-017: Clear Error Messages for Failures
**User Story**: US-011 (Clear error messages for failures)
**Priority**: P1

**Preconditions**:
- SDK initialized

**Test Steps**:
1. Trigger CLI spawn failure (invalid/missing binary)
2. Verify error includes: path attempted, resolution hints
3. Trigger protocol error (malformed JSON from CLI mock)
4. Verify error includes: message type expected, actual content hint
5. Verify errors do not include sensitive data (tokens, secrets, env vars)

**Expected Results**:
- Spawn errors: path + "check CLI installation" + download link
- Protocol errors: message type + format expectation
- No credentials/tokens/secrets leaked in error messages

**Pass Criteria**: Errors are actionable, helpful, and safe

---

### AT-018: TypeScript Type Coverage
**User Story**: US-012 (TypeScript types and JSDoc)
**Priority**: P1

**Preconditions**:
- SDK package with type definitions (.d.ts)

**Test Steps**:
1. Import SDK in TypeScript project with `strict: true`
2. Verify `LimeriqClient` and all public APIs have types
3. Verify event payloads are typed (no `any` in signatures)
4. Verify options objects have typed properties with JSDoc
5. Verify IDE autocomplete works for all APIs and callbacks
6. Run `tsc --noEmit` on consuming project

**Expected Results**:
- No `any` in public API signatures
- Autocomplete for callbacks, options, and events
- No type errors in strict mode
- JSDoc comments provide inline documentation

**Pass Criteria**: Full type coverage, IDE support, strict mode passes

---

### AT-019: Debug Logging Enablement
**User Story**: US-013 (Enable debug logging)
**Priority**: P1

**Preconditions**:
- SDK initialized

**Test Steps**:
1. Enable debug via `debug: true` option
2. Run workflow and capture logs
3. Verify inbound/outbound protocol messages logged
4. Verify timestamps on all log entries
5. Verify sensitive fields (tokens, secrets, API keys) are redacted
6. Enable debug via `LIMERIQ_DEBUG=true` env var
7. Verify same logging behavior as option-based enablement

**Expected Results**:
- Debug shows protocol traffic with timestamps
- Secrets redacted (`[REDACTED]` or `***`)
- Env var works as alternative to option
- Logs are readable and structured

**Pass Criteria**: Debug logging comprehensive, timestamped, and safe

---

## P2 Acceptance Tests (Nice to Have)

### AT-020: Runtime Options (cwd/model/env)
**User Story**: US-014 (Set runtime options)
**Priority**: P2

**Preconditions**:
- SDK initialized
- Workflow file in alternate directory

**Test Steps**:
1. Run workflow with `cwd: '/custom/path'`
2. Verify CLI executes in specified directory
3. Run workflow with `model: 'opus'`
4. Verify model override passed to CLI
5. Run workflow with `env: { CUSTOM_VAR: 'value' }`
6. Verify env vars available to CLI process
7. Run workflow with invalid cwd (non-existent)
8. Verify validation error before spawn

**Expected Results**:
- cwd changes execution directory
- model override affects workflow execution
- env vars propagated to CLI process
- Invalid options fail with clear validation errors

**Pass Criteria**: Runtime options work as documented with validation

---

### AT-021: Documentation Completeness
**User Story**: US-015 (Concise docs and examples)
**Priority**: P2

**Preconditions**:
- SDK documentation available

**Test Steps**:
1. Follow getting-started guide
2. Verify workflow runs in < 50 lines of code
3. Verify docs cover approval callbacks with examples
4. Verify docs cover question callbacks with examples
5. Verify docs cover session resume with examples
6. Verify CLI example walkthrough present and working
7. Verify Electron example walkthrough present and working

**Expected Results**:
- Getting started is brief (< 50 LOC) and functional
- All core features documented with code examples
- Examples have step-by-step walkthroughs
- Docs enable self-service integration

**Pass Criteria**: Docs enable independent integration without support

---

## Acceptance Test Summary

| Priority | Total Tests | Required for Gate |
|----------|-------------|-------------------|
| P0 | 13 | All 13 (MVP) |
| P1 | 6 | All 6 (Production) |
| P2 | 2 | 0 (Recommended) |

**MVP Gate**: All P0 tests must pass (13 tests)
**Production Gate**: All P0 + P1 tests must pass (19 tests)
**Full Release**: All tests should pass (21 tests)

---

## Traceability Matrix

| User Story | Acceptance Tests |
|------------|------------------|
| US-001 | AT-001, AT-002 |
| US-002 | AT-003, AT-004, AT-013 |
| US-003 | AT-005, AT-006, AT-013 |
| US-004 | AT-007, AT-008 |
| US-005 | AT-009 |
| US-006 | AT-010, AT-011 |
| US-007 | AT-012 |
| US-008 | AT-014 |
| US-009 | AT-015 |
| US-010 | AT-016 |
| US-011 | AT-017 |
| US-012 | AT-018 |
| US-013 | AT-019 |
| US-014 | AT-020 |
| US-015 | AT-021 |

---

## Review Adjustments (2026-01-16)

- Confirmed 21 tests provide adequate coverage per PLAN_GAPS.md analysis
- Confirmed AT-007/AT-008 include rationale field per HARNESS_API_CONTRACT.md
- Confirmed AT-009 includes context field per HARNESS_API_CONTRACT.md
- Confirmed AT-012 covers SEC-001 through SEC-007 requirements
- Note: SEC-008 (input validation) coverage implicit in AT-004 (invalid workflow handling)
