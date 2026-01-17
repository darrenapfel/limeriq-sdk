# Harness API Contract: limerIQ Embedded SDK

**CANONICAL** | **Version**: 2.0.0 | **Date**: 2026-01-16

## Executive Summary

This document specifies the complete API contract for the limerIQ SDK. The SDK wraps the limerIQ CLI and exposes a TypeScript-first interface for running workflows, handling approvals, responding to questions, and processing events. All communication uses the FROZEN StreamProtocol v1.0.0 over stdio.

**Design Principles**:
1. **Type-safe**: Full TypeScript types for all inputs, outputs, and events
2. **Callback-driven**: Host application provides callbacks; SDK invokes them
3. **Event-sourced**: All state changes emitted as sequenced events
4. **Secure by default**: Empty allowlist, approval required for all tools

---

## 1. SDK Client Interface

### 1.1 Primary Class

```typescript
/**
 * Main SDK client for running limerIQ workflows.
 *
 * @example
 * const client = new LimeriqClient({
 *   onApprovalRequired: async (req) => showDialog(req),
 *   onQuestion: async (q) => promptUser(q),
 *   onEvent: (e) => logEvent(e),
 * });
 */
export class LimeriqClient {
  constructor(options: LimeriqClientOptions);

  /** Run a workflow and return a session handle */
  runWorkflow(options: RunWorkflowOptions): Promise<SessionHandle>;

  /** Resume a previously interrupted session */
  resumeSession(options: ResumeOptions): Promise<SessionHandle>;

  /** Dispose of client resources */
  dispose(): Promise<void>;
}
```

### 1.2 Client Options

```typescript
interface LimeriqClientOptions {
  //--- CLI Configuration ---

  /** Path to limeriq CLI binary (auto-discovered from PATH if omitted) */
  cliPath?: string;

  /** Enable verbose logging. Also enabled via LIMERIQ_DEBUG=true env var. */
  debug?: boolean;

  //--- Core Callbacks (required for interactive workflows) ---

  /**
   * Called when a tool requires approval before execution.
   * MUST return a decision within the configured timeout.
   * If omitted and headlessApprovals=false, approvals will timeout.
   */
  onApprovalRequired?: ApprovalCallback;

  /**
   * Called when the AI asks a question during interactive steps.
   * If omitted, questions will timeout.
   */
  onQuestion?: QuestionCallback;

  //--- Optional Callbacks ---

  /** Called for all events (lifecycle, messages, progress) */
  onEvent?: EventCallback;

  /** Called on errors (recoverable and non-recoverable) */
  onError?: ErrorCallback;

  /** Called on security warnings (prompt injection detection, etc.) */
  onSecurityWarning?: SecurityWarningCallback;

  //--- Security Configuration ---

  /** Security policy for approvals and access control */
  security?: SecurityOptions;

  //--- Audit Configuration ---

  /** Audit log configuration */
  audit?: AuditOptions;
}
```

### 1.3 Security Options

```typescript
interface SecurityOptions {
  /**
   * Tools pre-approved for execution without callback.
   * Supports exact names and glob patterns.
   * Default: [] (empty = all tools require approval)
   *
   * @example ['Read', 'Glob', 'Grep']  // Read-only tools
   * @example ['mcp__*']                 // All MCP tools
   * @example ['Bash:ls*', 'Bash:cat*'] // Specific bash commands
   */
  allowlist?: string[];

  /**
   * File path patterns allowed for operations.
   * Supports glob patterns with negation.
   * Default: [] (empty = all paths require approval)
   *
   * @example ['./src/**', './docs/**', '!**/.env*']
   */
  allowedPaths?: string[];

  /**
   * Enable headless mode (auto-approve all non-allowlisted tools).
   * DANGEROUS: Only enable in trusted automated environments.
   * Default: false
   */
  headlessApprovals?: boolean;

  /**
   * Timeout in milliseconds for approval callbacks.
   * undefined = wait forever, 0 = deny immediately
   * Default: undefined
   */
  approvalTimeout?: number;
}

interface AuditOptions {
  /** Write audit entries to file */
  file?: string;

  /** Write audit entries to console */
  console?: boolean;

  /** Custom audit handler */
  handler?: (entry: AuditEntry) => void;

  /** Include redacted params in audit */
  includeParams?: boolean;  // default: false
}
```

---

## 2. Workflow Execution

### 2.1 Run Workflow Options

```typescript
interface RunWorkflowOptions {
  /**
   * Path to workflow YAML file.
   * Required. Can be absolute or relative to cwd.
   */
  workflow: string;

  /**
   * Initial prompt/task description for the workflow.
   * Required. Passed via stdin to avoid shell escaping issues.
   */
  prompt: string;

  /**
   * Working directory for CLI execution.
   * Default: process.cwd()
   */
  cwd?: string;

  /**
   * Model override (e.g., 'opus', 'haiku', 'gpt-5.1-codex').
   * Default: workflow's default model
   */
  model?: string;

  /**
   * Additional environment variables for CLI process.
   * Merged with process.env; SDK vars take precedence.
   */
  env?: Record<string, string>;

  /**
   * Output verbosity mode.
   * 'output' = final outputs only
   * 'full' = all step outputs
   * Default: 'output'
   */
  outputMode?: 'output' | 'full';

  /**
   * Maximum execution time in seconds.
   * undefined = no timeout
   * Default: undefined
   */
  timeout?: number;

  /**
   * Initial variables to pass to workflow.
   */
  variables?: Record<string, unknown>;
}
```

### 2.2 Resume Options

```typescript
interface ResumeOptions {
  /**
   * Session ID from a previous run.
   * Required for resume.
   */
  sessionId: string;

  /**
   * Optional prompt for continuing the workflow.
   * If omitted, continues from last checkpoint.
   */
  prompt?: string;
}
```

### 2.3 Session Handle

```typescript
/**
 * Handle returned from runWorkflow() for controlling execution.
 */
interface SessionHandle {
  /** Unique session identifier (UUID v4) */
  readonly sessionId: string;

  /** Current session state */
  readonly state: SessionState;

  /**
   * Stop the workflow gracefully.
   * Allows current step to complete cleanup.
   */
  stop(): Promise<void>;

  /**
   * Cancel the workflow immediately.
   * No cleanup; process is killed.
   */
  cancel(): Promise<void>;

  /**
   * Wait for workflow to reach terminal state.
   * Resolves with final result.
   */
  waitForCompletion(): Promise<WorkflowResult>;

  /**
   * Get buffered event history.
   * Limited to last N events (configurable).
   */
  getEventHistory(): SDKEvent[];

  /**
   * Subscribe to events for this session.
   * Returns unsubscribe function.
   */
  subscribe(callback: EventCallback): () => void;
}

type SessionState =
  | 'created'    // Initialized, not yet started
  | 'running'    // Actively executing
  | 'paused'     // Waiting for approval/question response
  | 'completed'  // Successfully finished
  | 'failed'     // Terminated with error
  | 'stopped';   // User-requested stop

interface WorkflowResult {
  /** Final status */
  status: 'completed' | 'failed' | 'stopped';

  /** Output values from workflow (if completed) */
  outputs?: Record<string, unknown>;

  /** Error information (if failed) */
  error?: SDKError;

  /** Total duration in milliseconds */
  duration: number;

  /** Number of steps completed */
  stepsCompleted: number;

  /** Session ID for potential resume */
  sessionId: string;
}
```

---

## 3. Callback Interfaces

### 3.1 Approval Callback

```typescript
/**
 * Called when a tool requires approval before execution.
 *
 * @param request - Details about the tool and operation
 * @returns Promise resolving to approval decision
 * @throws If callback throws, approval is denied with error message
 */
type ApprovalCallback = (request: ApprovalRequest) => Promise<ApprovalResponse>;

interface ApprovalRequest {
  /** Unique ID for this approval request */
  requestId: string;

  /** Tool name (e.g., 'Edit', 'Bash', 'Write') */
  tool: string;

  /** Tool parameters (varies by tool) */
  params: Record<string, unknown>;

  /** AI's rationale for why this tool is needed */
  rationale: string;

  /** Assessed risk level */
  riskLevel?: 'low' | 'medium' | 'high';

  /** Current step context */
  stepId?: string;
  stepName?: string;
}

interface ApprovalResponse {
  /** Decision */
  decision: 'approve' | 'deny';

  /** Optional reason for denial (shown to AI) */
  reason?: string;

  /** Optional: remember this decision for session */
  rememberForSession?: boolean;
}
```

### 3.2 Question Callback

```typescript
/**
 * Called when the AI asks a question during interactive steps.
 *
 * @param question - The question details
 * @returns Promise resolving to user's answer
 */
type QuestionCallback = (question: QuestionRequest) => Promise<QuestionResponse>;

interface QuestionRequest {
  /** Unique ID for this question */
  questionId: string;

  /** The question text from the AI */
  prompt: string;

  /** Additional context about why this question is being asked */
  context?: string;

  /** Step context */
  stepId?: string;
  stepName?: string;

  /** Conversation turn number (1-based) */
  turnNumber: number;

  /** Suggested response format (if any) */
  suggestedFormat?: 'text' | 'choice' | 'confirmation';

  /** Choices (if suggestedFormat is 'choice') */
  choices?: string[];
}

interface QuestionResponse {
  /** User's answer */
  answer: string;

  /** Optional: end the interactive conversation */
  endConversation?: boolean;
}
```

### 3.3 Event Callback

```typescript
/**
 * Called for all SDK events.
 * Events are delivered in sequence order.
 */
type EventCallback = (event: SDKEvent) => void;
```

### 3.4 Error Callback

```typescript
/**
 * Called when errors occur.
 */
type ErrorCallback = (error: SDKError) => void;

interface SDKError {
  /** Machine-readable error code */
  code: SDKErrorCode;

  /** Human-readable error message */
  message: string;

  /** Additional error details */
  details?: Record<string, unknown>;

  /** Whether the error is recoverable */
  recoverable: boolean;

  /** Suggested resolution (if known) */
  resolution?: string;
}

type SDKErrorCode =
  | 'CLI_NOT_FOUND'      // CLI binary not found at path
  | 'CLI_SPAWN_FAILED'   // Failed to spawn CLI process
  | 'CLI_VERSION_MISMATCH' // CLI version incompatible
  | 'WORKFLOW_NOT_FOUND' // Workflow file doesn't exist
  | 'WORKFLOW_INVALID'   // Workflow YAML is invalid
  | 'PROTOCOL_ERROR'     // Malformed protocol message
  | 'SESSION_NOT_FOUND'  // Session ID doesn't exist
  | 'SESSION_NOT_RESUMABLE' // Session in non-resumable state
  | 'TIMEOUT'            // Execution timeout exceeded
  | 'APPROVAL_TIMEOUT'   // Approval callback timed out
  | 'APPROVAL_DENIED'    // Tool execution denied
  | 'QUESTION_TIMEOUT'   // Question callback timed out
  | 'INTERNAL_ERROR';    // Unexpected internal error
```

### 3.5 Security Warning Callback

```typescript
/**
 * Called on security warnings (prompt injection detection, etc.)
 */
type SecurityWarningCallback = (warning: SecurityWarning) => void;

interface SecurityWarning {
  /** Warning type */
  type: 'prompt-injection' | 'secret-detected' | 'path-traversal';

  /** Warning message */
  message: string;

  /** Pattern that triggered the warning */
  pattern?: string;

  /** Input excerpt (sanitized) */
  excerpt?: string;
}
```

---

## 4. Event Model

### 4.1 Event Envelope

```typescript
/**
 * All events share this envelope structure.
 */
interface SDKEvent<T = unknown> {
  /** Event type identifier */
  type: SDKEventType;

  /** Session this event belongs to */
  sessionId: string;

  /** Monotonically increasing sequence number */
  sequence: number;

  /** ISO 8601 timestamp */
  timestamp: string;

  /** Event-specific payload */
  payload: T;
}

type SDKEventType =
  // Lifecycle events
  | 'workflow-started'
  | 'workflow-completed'
  | 'workflow-failed'
  | 'workflow-stopped'
  | 'step-started'
  | 'step-completed'
  | 'step-failed'
  // Content events
  | 'message'
  | 'tool-use'
  | 'tool-result'
  // Interaction events
  | 'approval-required'
  | 'approval-resolved'
  | 'question'
  | 'question-answered'
  // Progress events
  | 'progress'
  // Debug events
  | 'debug';
```

### 4.2 Lifecycle Event Payloads

```typescript
interface WorkflowStartedPayload {
  workflowPath: string;
  workflowName: string;
  workflowId: string;
  totalSteps: number;
  entryStep: string;
  cliVersion: string;
}

interface WorkflowCompletedPayload {
  outputs: Record<string, unknown>;
  duration: number;
  stepsCompleted: number;
  stepsFailed: number;
}

interface WorkflowFailedPayload {
  error: string;
  errorCode?: string;
  failedStep?: string;
  failedStepName?: string;
  duration: number;
  recoverable: boolean;
}

interface WorkflowStoppedPayload {
  reason: 'user-requested' | 'timeout' | 'approval-denied';
  lastCompletedStep?: string;
  duration: number;
}
```

### 4.3 Step Event Payloads

```typescript
interface StepStartedPayload {
  stepId: string;
  stepName: string;
  stepType: string;
  stepNumber: number;
  totalSteps: number;
  model?: string;
}

interface StepCompletedPayload {
  stepId: string;
  stepName: string;
  duration: number;
  outputs?: Record<string, unknown>;
}

interface StepFailedPayload {
  stepId: string;
  stepName: string;
  error: string;
  duration: number;
  recoverable: boolean;
}
```

### 4.4 Content Event Payloads

```typescript
interface MessagePayload {
  role: 'assistant' | 'user' | 'system';
  content: string;
  stepId?: string;
  messageType: 'text' | 'code' | 'thought';
}

interface ToolUsePayload {
  toolId: string;
  tool: string;
  params: Record<string, unknown>;
  stepId?: string;
}

interface ToolResultPayload {
  toolId: string;
  tool: string;
  result: unknown;
  success: boolean;
  stepId?: string;
}
```

### 4.5 Interaction Event Payloads

```typescript
interface ApprovalRequiredPayload {
  requestId: string;
  tool: string;
  params: Record<string, unknown>;
  rationale: string;
  riskLevel?: 'low' | 'medium' | 'high';
  stepId?: string;
}

interface ApprovalResolvedPayload {
  requestId: string;
  decision: 'approved' | 'denied';
  reason?: string;
  source: 'callback' | 'allowlist' | 'headless' | 'timeout';
  duration: number;
}

interface QuestionPayload {
  questionId: string;
  prompt: string;
  context?: string;
  stepId?: string;
  turnNumber: number;
}

interface QuestionAnsweredPayload {
  questionId: string;
  answer: string;
  turnNumber: number;
  duration: number;
}
```

### 4.6 Progress Payload

```typescript
interface ProgressPayload {
  /** Current step number (1-based) */
  currentStep: number;

  /** Total steps in workflow */
  totalSteps: number;

  /** Current step ID */
  stepId: string;

  /** Progress percentage (0-100) */
  percentage: number;

  /** Estimated time remaining in ms (if calculable) */
  estimatedTimeRemaining?: number;
}
```

---

## 5. Protocol Mapping

### 5.1 SDK Actions → CLI Messages

| SDK Method | StreamProtocol Message |
|------------|------------------------|
| `runWorkflow()` | `{ type: 'start-workflow', workflow, prompt, ... }` |
| `handle.stop()` | `{ type: 'stop-workflow', graceful: true }` |
| `handle.cancel()` | `{ type: 'stop-workflow', graceful: false }` |
| Approval callback returns approve | `{ type: 'approval-response', approved: true }` |
| Approval callback returns deny | `{ type: 'approval-response', approved: false, reason }` |
| Question callback returns | `{ type: 'question-response', response }` |
| `resumeSession()` | `{ type: 'reconnect', sessionId }` |

### 5.2 CLI Messages → SDK Events

| StreamProtocol Message | SDK Event Type |
|------------------------|----------------|
| `workflow-started` | `workflow-started` |
| `workflow-completed` | `workflow-completed` |
| `workflow-failed` | `workflow-failed` |
| `node-update` (started) | `step-started` |
| `node-update` (completed) | `step-completed` |
| `node-update` (failed) | `step-failed` |
| `message-batch` | `message` (multiple) |
| `tool-use` | `tool-use` |
| `tool-result` | `tool-result` |
| `approval-request` | `approval-required` |
| `question-request` | `question` |
| `progress` | `progress` |
| `debug` | `debug` |
| `session-update` | internal state update |

---

## 6. Lifecycle State Machine

```
                    ┌──────────────────┐
                    │     created      │
                    └────────┬─────────┘
                             │ runWorkflow()
                             ▼
                    ┌──────────────────┐
          ┌────────│     running      │←────────┐
          │        └────────┬─────────┘         │
          │                 │                   │
          │    ┌────────────┼────────────┐      │
          │    │            │            │      │
          │    ▼            ▼            ▼      │
     stop()/cancel()  approval    question    resume()
          │         required     required      │
          │            │            │          │
          │            ▼            ▼          │
          │        ┌──────────────────┐        │
          │        │      paused      │────────┘
          │        └────────┬─────────┘  (response)
          │                 │
          │    ┌────────────┼────────────┐
          │    │            │            │
          ▼    ▼            ▼            ▼
    ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
    │   stopped    │ │  completed   │ │    failed    │
    └──────────────┘ └──────────────┘ └──────────────┘
           │                │                │
           └────────────────┼────────────────┘
                            │
                    [terminal state]
                            │
                            ▼
                    ┌──────────────────┐
                    │    resumable     │ (if session persisted)
                    └──────────────────┘
```

### State Definitions

| State | Description | Transitions |
|-------|-------------|-------------|
| created | SDK initialized, no workflow started | → running |
| running | Workflow actively executing | → paused, completed, failed, stopped |
| paused | Waiting for approval or question response | → running, stopped |
| resumable | Session can be resumed after interruption | → running |
| completed | Workflow finished successfully | Terminal |
| failed | Workflow terminated with error | Terminal |
| stopped | Workflow stopped by user/timeout | Terminal |

---

## 7. Error Handling Contract

### 7.1 Error Categories

| Category | Codes | Recovery |
|----------|-------|----------|
| Configuration | `CLI_NOT_FOUND`, `CLI_VERSION_MISMATCH` | Fix configuration |
| Input | `WORKFLOW_NOT_FOUND`, `WORKFLOW_INVALID` | Fix input |
| Protocol | `PROTOCOL_ERROR` | Report bug |
| Session | `SESSION_NOT_FOUND`, `SESSION_NOT_RESUMABLE` | Start new session |
| Timeout | `TIMEOUT`, `APPROVAL_TIMEOUT`, `QUESTION_TIMEOUT` | Retry or increase timeout |
| Runtime | `APPROVAL_DENIED`, `INTERNAL_ERROR` | Depends on context |

### 7.2 Error Response Contract

All errors include:
- **code**: Machine-readable identifier
- **message**: Human-readable description (no sensitive data)
- **recoverable**: Boolean indicating if retry might succeed
- **resolution**: Suggested fix (when known)

---

## 8. Usage Examples

### 8.1 Basic Workflow

```typescript
import { LimeriqClient } from '@limeriq/sdk';

const client = new LimeriqClient({
  onApprovalRequired: async (req) => {
    const userApproved = await showApprovalDialog(req.tool, req.rationale);
    return { decision: userApproved ? 'approve' : 'deny' };
  },
  onEvent: (event) => {
    console.log(`[${event.type}]`, event.payload);
  },
});

const handle = await client.runWorkflow({
  workflow: './workflows/generate-report.yaml',
  prompt: 'Generate Q4 sales report for ACME Corp',
  cwd: '/home/user/projects/reports',
});

const result = await handle.waitForCompletion();
console.log('Report outputs:', result.outputs);
```

### 8.2 With Security Policy

```typescript
const client = new LimeriqClient({
  security: {
    // Pre-approve read-only tools
    allowlist: ['Read', 'Glob', 'Grep', 'WebFetch'],
    // Restrict file access
    allowedPaths: ['./src/**', './docs/**', '!**/.env*'],
  },
  // Log all security decisions
  audit: { file: './audit.log' },
  onApprovalRequired: showApprovalUI,
});
```

### 8.3 Interactive Workflow

```typescript
const client = new LimeriqClient({
  onQuestion: async (q) => {
    const answer = await showQuestionDialog(q.prompt, q.choices);
    return { answer };
  },
  onApprovalRequired: async (req) => ({ decision: 'approve' }),
});

const handle = await client.runWorkflow({
  workflow: './workflows/guided-setup.yaml',
  prompt: 'Set up my new project',
});
```

### 8.4 Session Resume

```typescript
// First run (interrupted)
const handle1 = await client.runWorkflow({ ... });
const sessionId = handle1.sessionId;
// ... application closes ...

// Later: resume
const handle2 = await client.resumeSession({ sessionId });
const result = await handle2.waitForCompletion();
```

### 8.5 Electron Integration

```typescript
// Main process
import { LimeriqClient } from '@limeriq/sdk';
import { ipcMain, BrowserWindow } from 'electron';

const client = new LimeriqClient({
  onApprovalRequired: async (req) => {
    return new Promise((resolve) => {
      mainWindow.webContents.send('approval-required', req);
      ipcMain.once('approval-response', (_, response) => {
        resolve(response);
      });
    });
  },
  onEvent: (event) => {
    mainWindow.webContents.send('sdk-event', event);
  },
});

ipcMain.handle('run-workflow', async (_, options) => {
  const handle = await client.runWorkflow(options);
  return handle.sessionId;
});
```

### 8.6 CI/Headless Mode

```typescript
const client = new LimeriqClient({
  security: {
    headlessApprovals: true,
    allowlist: ['Read', 'Glob', 'Grep'],  // Read-only tools only
    allowedPaths: ['./src/**', './test/**'],
    approvalTimeout: 0,  // Deny non-allowlisted immediately
  },
  audit: { file: './ci-audit.log' },
  // No callbacks needed in headless mode
});

const handle = await client.runWorkflow({
  workflow: './workflows/ci-check.yaml',
  prompt: 'Run code quality checks',
  timeout: 300,  // 5 minute timeout
});
```

---

## 9. Synthesis Notes

This canonical document synthesizes drafts from Opus and GPT parallel branches:

**From Opus Branch**:
- Complete event model with tool-use and tool-result events
- Security warning callback interface
- 13 error codes (more complete)
- Detailed lifecycle state machine diagram
- 5 usage examples including Electron integration
- Audit options in client configuration

**From GPT Branch**:
- Clean protocol mapping tables
- Compact state definitions
- Review adjustments section explaining alignment decisions
- Session timing clarifications

**Conflicts Resolved**:
| Conflict | Opus Approach | GPT Approach | Resolution |
|----------|---------------|--------------|------------|
| Event types | 16 types (includes tool-use/result) | 14 types | Used Opus (more complete) |
| Error codes | 13 codes | 9 codes | Used Opus (CLI_VERSION_MISMATCH, APPROVAL_DENIED valuable) |
| Security callback | `onSecurityWarning` present | Not present | Included from Opus |
| Audit config | In LimeriqClientOptions | Not present | Included from Opus |
| Examples | 5 examples | 3 examples | Used all 6 (merged unique examples) |

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 2.0.0 | SDK/Core Synthesis | Canonical synthesis from Opus and GPT parallel drafts |
| 2026-01-16 | 1.0.0 | Plan Review Synthesis | Initial creation per review findings |
