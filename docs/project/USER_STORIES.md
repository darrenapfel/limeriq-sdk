# User Stories: limerIQ Embedded SDK

## Overview
User stories for the limerIQ Embedded SDK, organized by priority and epic. IDs are unique and prioritized (P0/P1/P2).

## Story Index
| ID | Priority | Epic | Title |
|----|----------|------|-------|
| US-001 | P0 | Core SDK | Configure CLI binary path |
| US-002 | P0 | Core SDK | Start a workflow and receive sessionId |
| US-003 | P0 | Lifecycle Events | Receive streaming lifecycle events |
| US-004 | P0 | Security & Approvals | Handle tool approval requests |
| US-005 | P0 | Interactive UX | Respond to AI questions |
| US-006 | P0 | Sessions | Resume workflows by sessionId |
| US-007 | P0 | Security Defaults | Use locked-down defaults with allowlists |
| US-008 | P1 | Example Apps | Run CLI reference app |
| US-009 | P1 | Example Apps | Run Electron reference app |
| US-010 | P1 | Compatibility | SDK/CLI compatibility checks |
| US-011 | P1 | Diagnostics | Clear error messages for failures |
| US-012 | P1 | Developer Experience | TypeScript types and JSDoc |
| US-013 | P1 | Diagnostics | Enable debug logging |
| US-014 | P2 | Advanced Config | Set runtime options (cwd/model/env) |
| US-015 | P2 | Documentation | Concise docs and examples |

## Epic: Core SDK

### US-001: Configure CLI binary path (P0)
**As an** enterprise developer
**I want** to configure the limeriq CLI binary path
**So that** the SDK can reliably launch workflows in production environments

**Acceptance Criteria**:
1. Given an explicit CLI path, the SDK validates the binary exists before starting.
2. If no path is provided, the SDK attempts to resolve the CLI from the system PATH.
3. If the CLI cannot be found, the SDK returns a clear, actionable error.
4. The configured path is used for all workflow runs and restarts.

### US-002: Start a workflow and receive sessionId (P0)
**As an** app developer
**I want** to start a workflow with a prompt and options and receive a sessionId
**So that** I can manage lifecycle and state programmatically

**Acceptance Criteria**:
1. Given a workflow path and prompt, calling `runWorkflow()` starts execution.
2. The SDK returns a sessionId and a handle for controlling lifecycle (stop/cancel).
3. A `workflow-started` event is emitted before any step events.
4. Invalid workflow paths return a clear error before spawning the CLI.

## Epic: Lifecycle Events

### US-003: Receive streaming lifecycle events (P0)
**As an** app developer
**I want** streaming lifecycle events (start, progress, message, complete, error)
**So that** I can keep users informed in real time

**Acceptance Criteria**:
1. Events are emitted in order with a monotonic sequence identifier.
2. Each event includes the workflow/session identifier.
3. Step start/complete events include step IDs and timing metadata.
4. Completion events include outputs when available.

## Epic: Security & Approvals

### US-004: Handle tool approval requests (P0)
**As an** app developer
**I want** approval callbacks and a response API for tool execution
**So that** I can implement my organization's security policy

**Acceptance Criteria**:
1. When a tool approval is required, the SDK invokes `onApprovalRequired`.
2. The callback includes tool name, parameters, and rationale/context.
3. The host can approve or deny; the decision is sent back to the workflow.
4. Denials include an optional reason that is visible in workflow logs.

## Epic: Interactive UX

### US-005: Respond to AI questions (P0)
**As an** application developer
**I want** to handle questions from the AI during workflow execution
**So that** I can implement custom UI for user interaction

**Acceptance Criteria**:
1. Questions trigger an `onQuestion` callback with prompt text and context.
2. The host can provide a response that continues the workflow.
3. Multi-turn question flows are supported without losing context.

## Epic: Sessions

### US-006: Resume workflows by sessionId (P0)
**As an** application developer
**I want** to resume workflows that were interrupted
**So that** users don't lose progress due to crashes or restarts

**Acceptance Criteria**:
1. Calling `resumeSession(sessionId)` continues from the last checkpoint.
2. Pending events are re-emitted after resume.
3. Invalid session IDs return a clear error message.

## Epic: Security Defaults

### US-007: Use locked-down defaults with allowlists (P0)
**As a** security administrator
**I want** headless approvals disabled by default and explicit allowlists
**So that** embedded apps are safe by default

**Acceptance Criteria**:
1. Default mode requires explicit approval for all tool executions.
2. Allowlists are empty by default and must be explicitly configured.
3. Enabling headless approvals requires explicit opt-in configuration.
4. Security-relevant decisions are logged for auditability.

## Epic: Example Apps

### US-008: Run CLI reference app (P1)
**As a** developer evaluating the SDK
**I want** a working CLI reference app
**So that** I can understand usage patterns quickly

**Acceptance Criteria**:
1. `npm install && npm start` runs the CLI example.
2. The app can select and run a sample workflow.
3. Streaming progress and prompts render in the terminal.

### US-009: Run Electron reference app (P1)
**As a** desktop app developer
**I want** an Electron reference app with UI mapping guidance
**So that** I can wire SDK events into a desktop UI safely

**Acceptance Criteria**:
1. The Electron example launches and runs a workflow end-to-end.
2. UI displays streaming events, approvals, and questions.
3. Documentation explains the event-to-UI wiring and IPC boundaries.

## Epic: Compatibility

### US-010: SDK/CLI compatibility checks (P1)
**As a** platform engineer
**I want** SDK/CLI compatibility checks or warnings
**So that** version skew regressions are detected early

**Acceptance Criteria**:
1. The SDK detects CLI version at startup or run invocation.
2. If versions are incompatible, a warning or error is emitted.
3. Documentation explains supported version ranges and overrides.

## Epic: Diagnostics

### US-011: Clear error messages for failures (P1)
**As a** product engineer
**I want** clear error messages for protocol/CLI failures
**So that** I can diagnose issues quickly

**Acceptance Criteria**:
1. CLI spawn failures include path, exit code, and resolution hints.
2. Protocol errors include message type and expected/actual details.
3. Errors avoid leaking sensitive data by default.

### US-013: Enable debug logging (P1)
**As a** developer troubleshooting issues
**I want** debug logging for SDK and protocol traffic
**So that** I can trace failures end-to-end

**Acceptance Criteria**:
1. Debug logging can be enabled via option or environment variable.
2. Logs include inbound/outbound protocol messages and timestamps.
3. Sensitive fields are redacted by default.

## Epic: Developer Experience

### US-012: TypeScript types and JSDoc (P1)
**As a** TypeScript developer
**I want** full type coverage for the SDK API
**So that** I get autocomplete and type checking in my IDE

**Acceptance Criteria**:
1. All public APIs export types with no `any` in signatures.
2. Event payloads are typed and documented with JSDoc.
3. Autocomplete works for options objects and callbacks.

## Epic: Advanced Config

### US-014: Set runtime options (cwd/model/env) (P2)
**As an** app developer
**I want** to pass runtime options such as cwd, model overrides, and env files
**So that** I can tune behavior per use case

**Acceptance Criteria**:
1. SDK accepts cwd and validates it exists before execution.
2. SDK accepts model overrides and passes them to the CLI.
3. SDK supports env files or explicit env vars for provider auth.

## Epic: Documentation

### US-015: Concise docs and examples (P2)
**As an** OSS developer
**I want** concise documentation and examples
**So that** I can embed limerIQ without internal guidance

**Acceptance Criteria**:
1. Getting-started guide runs a workflow in < 50 lines of code.
2. Docs cover callbacks for approvals/questions and session resume.
3. Docs include CLI/Electron example walkthroughs.

---

## Review Adjustments (2026-01-16)

- Confirmed US-008/US-009 (reference apps) remain P1 per DEC-002
- Confirmed US-006 "checkpoint" semantics defined in DECISIONS.md (DEC-007)
- Confirmed US-007 allowlist format specified in SECURITY_POLICY.md (DEC-004)
- No content changes required; document aligned with review findings
