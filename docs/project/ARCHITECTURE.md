# Architecture: limerIQ Embedded SDK

## Overview
The limerIQ Embedded SDK is a Node.js/TypeScript wrapper around the existing limerIQ CLI. It spawns the CLI as a subprocess, communicates over stdio using the frozen StreamProtocol v1.0.0, and exposes a UI-agnostic, event-driven API for host applications (CLI tools, Electron apps, desktop apps, Node servers). The CLI remains the execution engine; the SDK is the harness.

## Goals
- Provide a stable SDK API for starting, monitoring, and resuming workflow runs.
- Reuse existing CLI behavior and StreamProtocol without protocol changes.
- Offer secure-by-default approvals with explicit allowlist configuration.
- Support multi-surface UI integration via callbacks (questions, approvals, progress).
- Enable session resume with event replay and monotonic sequencing.

## Non-Goals
- Browser SDK or web-only runtime
- Built-in UI components or theming
- StreamProtocol changes
- Cloud hosting or managed execution
- Workflow authoring or editing

## Design Principles
1. Minimal Coupling: SDK wraps CLI as a black box; no internal CLI imports at runtime.
2. Frozen Protocol: StreamProtocol v1.0.0 is treated as stable contract.
3. SDK-Only MVP: Core CLI changes are not required for initial delivery.
4. Secure by Default: Explicit approvals, opt-in allowlists, audit logging.
5. Event-Driven: Typed callbacks and lifecycle events, not polling.
6. Low Footprint: Prefer Node core modules for runtime dependencies.

## System Context

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Host Application                             │
│  (CLI Tool / Electron App / Desktop App / Node.js Server)           │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │                    @limeriq/sdk                              │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐   │   │
│  │  │ LimeriqClient│  │ Event Router │  │ Security Policy   │   │   │
│  │  │ - start/run  │  │ - callbacks  │  │ - allowlists      │   │   │
│  │  │ - resume     │  │ - replay     │  │ - headless mode   │   │   │
│  │  └──────┬───────┘  └──────────────┘  └───────────────────┘   │   │
│  │         │                                                    │   │
│  │  ┌──────▼──────┐                                             │   │
│  │  │ StdioTransport (JSON over stdio)                         │   │
│  │  └──────┬──────┘                                             │   │
│  └─────────│────────────────────────────────────────────────────┘   │
│            │ stdio (stdin/stdout)                                   │
└────────────│────────────────────────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────────────────────────┐
│                         limerIQ CLI                                 │
│  ┌───────────────┐  ┌──────────────────┐  ┌───────────────────┐    │
│  │ Orchestrator  │  │ WorkflowExecutor│  │ Step Handlers      │    │
│  │ (--stdio mode)│  │                  │  │                   │    │
│  └───────────────┘  └──────────────────┘  └───────────────────┘    │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ AI Providers: Claude | GPT (Codex) | Gemini                  │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

## Component Architecture

### 1) LimeriqClient (Public API)
- Primary entry point for `start/run`, `resume`, `stop`, and `dispose`.
- Returns a session handle with `sessionId` and control methods.

### 2) Binary Locator + Version Guard
- Resolves CLI path from explicit config, PATH fallback, and common install paths.
- Validates executable exists and is runnable.
- Emits compatibility warnings on SDK/CLI version divergence.

### 3) Process Manager
- Spawns one CLI process per workflow session.
- Tracks pid, exit codes, and termination reason.
- Ensures stream isolation (no multi-session mixing).

### 4) Stdio Transport
- JSON newline-delimited framing (aligned with `StdioClientTransport`).
- Line-buffered parsing, bounded queues, and defensive parsing of payload size.
- Emits transport errors on malformed data.

### 5) StreamProtocol Adapter
- Serializes outbound requests: start, stop, input, approvals, question responses.
- Parses inbound messages into typed events (27+ message types).
- Enforces monotonic sequence numbers and drop/defers out-of-order frames.

### 6) Event Router + Callback Adapter
- Normalizes event envelopes (`sessionId`, `seq`, `timestamp`, `type`).
- Maps protocol events to SDK callbacks: `onMessage`, `onApproval`, `onQuestion`, etc.
- Supports bounded replay for session resume.

### 7) Session Manager
- Persists session metadata and last sequence number for resume.
- Stores a bounded replay buffer to re-emit events on reconnect.

### 8) Approval and Policy Manager
- Default: explicit approval required for all sensitive actions.
- Allowlist scoping for tools and filesystem paths.
- Headless approvals are opt-in and auditable.

### 9) Error and Lifecycle Supervisor
- Converts protocol/process failures into terminal lifecycle states.
- Guarantees `onComplete` or `onError` fires once per session.
- Cleans up child process, transports, and timers.

## Lifecycle and Data Flow

### Start
1. Host app configures SDK (binary path, cwd, model, env overrides).
2. SDK resolves CLI binary and validates compatibility.
3. SDK spawns CLI in `--stdio` mode and opens transport.
4. SDK sends `start-workflow` with workflow path and options.
5. CLI replies with `workflow-started` and `sessionId`.

### Streaming Events
1. CLI streams protocol events over stdio.
2. SDK validates sequence ordering and event schema.
3. SDK dispatches normalized events to callbacks.
4. SDK buffers events for potential replay (bounded by size/time).

### Approvals and Questions
1. CLI emits approval or question requests.
2. SDK checks allowlists; if not matched, calls host callbacks.
3. Host responds; SDK sends approval/question responses back to CLI.

### Completion and Failure
1. CLI emits completion or failure events and exits.
2. SDK emits terminal lifecycle event and cleans resources.
3. Session state is marked terminal and no longer resumable.

### Resume
1. Host calls `resume(sessionId)`.
2. SDK spawns CLI in resume mode and requests state.
3. SDK replays buffered events then attaches to live stream.
4. Monotonic sequence enforcement prevents duplicates.

## Protocol Summary (StreamProtocol v1.0.0)

### Frontend → Backend (SDK → CLI)
- `start-workflow`
- `stop-workflow`
- `send-input`
- `approval-response`
- `question-response`
- `reconnect`

### Backend → Frontend (CLI → SDK)
- `workflow-started`
- `workflow-completed`
- `workflow-failed`
- `message-batch`
- `node-update`
- `approval-request`
- `question-request`
- `session-update`

## Data Model

### SessionRecord
- `sessionId`
- `workflowPath`
- `createdAt`
- `status` (running|paused|completed|failed|stopped)
- `lastSeq`
- `replayBuffer` (bounded)
- `cliVersion`, `sdkVersion`
- `allowlistHash`

### EventEnvelope
- `sessionId`
- `seq`
- `timestamp`
- `type`
- `payload`

## Security and Approvals
- Default deny: explicit approvals required for all tool actions.
- Allowlists for tools and path patterns (opt-in).
- Headless approvals are opt-in and must be explicitly enabled.
- Audit logging of approval decisions; redaction for sensitive tokens.

## Non-Functional Requirements

### Reliability
- Preserve event ordering; prevent lost or duplicated events.
- Emit terminal lifecycle event exactly once per session.

### Security
- Default deny for approvals with explicit allowlist configuration.
- No implicit headless approvals.

### Performance
- Sustain streaming without unbounded memory growth.
- Bounded replay buffers and payload size checks.

### Compatibility
- Warn on SDK/CLI version mismatch.
- Handle unknown message types gracefully.

### Portability
- Support macOS, Windows, and Linux with consistent path resolution.

### Observability
- Structured lifecycle events, error reporting, and audit logs.

## Risk Register

| ID | Risk | Likelihood | Severity | Mitigation |
|----|------|------------|----------|------------|
| R-001 | SDK/CLI version skew breaks protocol compatibility | Medium | High | Version checks on startup; warn on mismatch; document supported ranges |
| R-002 | Security misconfiguration allows unintended tool execution | Medium | Critical | Locked-down defaults; explicit opt-in for headless; audited approvals |
| R-003 | Backpressure or large payloads cause memory growth | Low | High | Bounded queues, max payload size, defensive parsing |
| R-004 | CLI binary not found or wrong version | Medium | Medium | Binary locator with PATH fallback and explicit validation |
| R-005 | Session resume replays duplicate or missing events | Medium | Medium | Monotonic sequence tracking; bounded replay buffer |
| R-006 | Electron packaging breaks binary discovery | Medium | Medium | Document packaging paths; allow explicit `binaryPath` |
| R-007 | Process crash leaves orphaned session state | Medium | Medium | Supervisor detects exit and marks terminal; cleanup on crash |
| R-008 | Multi-session concurrency mixes streams | Medium | Medium | Enforce one CLI process per session; isolate transports |
| R-009 | Error messages leak secrets | Low | High | Redaction layer for tokens/credentials |
| R-010 | Platform-specific stdio behavior causes protocol errors | Low | Medium | Cross-platform test matrix; document platform requirements |

## SDK-Only vs Core Changes
- MVP scope is SDK-only; CLI is used as-is with StreamProtocol v1.0.0.
- Core changes are only required if the protocol is revised or if CLI needs new resume/handshake commands beyond the frozen contract.

---

## Review Adjustments (2026-01-16)

- Confirmed all 10 risks (R-001 to R-010) now synced to PRD.md
- Confirmed SDK-only MVP is validated in SDK_VS_CORE_MATRIX.md (32/32 features SDK-only)
- Confirmed component names are canonical per DEC-009
- Note: InputValidator clarified as part of LimeriqClient (not separate component)
