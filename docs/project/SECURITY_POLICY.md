# Security Policy: limerIQ Embedded SDK

**CANONICAL** | **Version**: 2.0.0 | **Date**: 2026-01-16

## Executive Summary

This document defines the security model for the limerIQ Embedded SDK. The core principle is **secure by default**: all tool executions require explicit approval unless pre-authorized via allowlist. This policy covers approval flow, allowlist semantics, headless mode, input validation, prompt injection defense, secret redaction, and audit logging.

**Security Stance**: Deny by default, explicit opt-in for permissive modes.

---

## 1. Security Principles

### 1.1 Core Tenets

| # | Principle | Description |
|---|-----------|-------------|
| S1 | **Secure by Default** | Empty allowlist, approval required for all tools |
| S2 | **Explicit Opt-In** | Permissive modes require explicit configuration |
| S3 | **Defense in Depth** | Multiple validation layers |
| S4 | **Fail Closed** | On ambiguity, deny |
| S5 | **Audit Everything** | All security decisions logged |
| S6 | **Least Privilege** | Request minimum necessary permissions |
| S7 | **No Trust Assumption** | Validate all inputs, internal and external |

### 1.2 Threat Model

| Threat | Description | Likelihood | Impact | Mitigation |
|--------|-------------|------------|--------|------------|
| **T1** | Malicious workflow | Adversary creates workflow to exfiltrate data | Medium | Approval gates, path allowlists |
| **T2** | Prompt injection | User input manipulates AI behavior | Medium | Input sanitization, boundary markers |
| **T3** | Secret leakage | Sensitive data exposed in logs/errors | Medium | Redaction layer |
| **T4** | Unauthorized file access | AI accesses files outside allowed paths | High | Path allowlist, approval for file ops |
| **T5** | Session hijacking | Attacker resumes another user's session | Low | Session isolation, validation |
| **T6** | Supply chain attack | Malicious dependency | Low | Zero runtime dependencies |
| **T7** | Privilege escalation | Workflow gains host system privileges | Low | Process isolation, limited capabilities |

---

## 2. Approval Strategy

### 2.1 Approval Flow

```
┌─────────────────────────────────────────────────────────────────┐
│                    Tool Execution Request                        │
│                      (from CLI via stdio)                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│              1. Check Tool Allowlist                             │
│                                                                  │
│   Is tool in allowlist?                                          │
│   - Exact match: "Read" matches "Read"                          │
│   - Glob match: "mcp__*" matches "mcp__validator__check"        │
│   - Command match: "Bash:ls*" matches "Bash" with "ls -la"      │
└───────────────────────────┬─────────────────────────────────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
           MATCH                      NO MATCH
              │                           │
              ▼                           ▼
┌─────────────────────┐   ┌───────────────────────────────────────┐
│  2a. Check Path     │   │  2b. Check Headless Mode               │
│     Allowlist       │   │                                        │
│  (for file ops)     │   │  Is headlessApprovals: true?          │
└─────────┬───────────┘   └───────────────────┬───────────────────┘
          │                                   │
    ┌─────┴─────┐                   ┌─────────┴─────────┐
    │           │                   │                   │
  MATCH     NO MATCH            HEADLESS            INTERACTIVE
    │           │                   │                   │
    ▼           │                   ▼                   ▼
┌───────────┐   │         ┌─────────────────┐   ┌─────────────────┐
│ AUTO      │   │         │ AUTO APPROVE    │   │ INVOKE CALLBACK │
│ APPROVE   │   │         │ + AUDIT LOG     │   │ onApprovalReq() │
└───────────┘   │         └─────────────────┘   └────────┬────────┘
                │                                        │
                │                              ┌─────────┴─────────┐
                │                              │                   │
                │                          TIMEOUT            RESPONSE
                │                              │                   │
                │                              ▼                   ▼
                │                    ┌─────────────────┐   ┌───────────────┐
                │                    │ DENY            │   │ APPLY DECISION│
                │                    │ (timeout)       │   │ approve/deny  │
                │                    └─────────────────┘   └───────────────┘
                │
                ▼
        ┌───────────────────┐
        │ DENY              │
        │ (path not allowed)│
        └───────────────────┘
```

### 2.2 Default Configuration

```typescript
const SECURE_DEFAULTS: SecurityOptions = {
  // No tools pre-approved
  allowlist: [],

  // No paths pre-approved
  allowedPaths: [],

  // Require callback for every approval
  headlessApprovals: false,

  // Wait indefinitely for callback response
  approvalTimeout: undefined,

  // Audit logging disabled (host responsibility to enable)
  audit: undefined,
};
```

**Result**: Every tool execution triggers `onApprovalRequired` callback.

### 2.3 Allowlist Semantics

#### Tool Allowlist Patterns

| Pattern | Matches | Example |
|---------|---------|---------|
| Exact name | Single tool | `"Read"` → Read tool only |
| Glob `*` | Tools matching pattern | `"mcp__*"` → All MCP tools |
| Command-specific | Tool + command prefix | `"Bash:ls*"` → Bash with ls commands |
| Category | Tool category | `"read-only"` → Read, Glob, Grep (predefined) |

```typescript
interface SecurityOptions {
  /**
   * Tools pre-approved without callback.
   * Patterns evaluated in order; first match wins.
   * Empty array = all tools require approval (SECURE DEFAULT).
   */
  allowlist?: string[];
}

// Example configurations:
const readOnlyAllowlist = ['Read', 'Glob', 'Grep', 'WebFetch'];
const mcpAllowlist = ['mcp__*'];  // All MCP tools
const bashLimitedAllowlist = ['Bash:ls*', 'Bash:cat*', 'Bash:pwd'];
```

#### Path Allowlist Patterns

| Pattern | Matches | Example |
|---------|---------|---------|
| Directory glob | All files in directory | `"./src/**"` |
| File glob | Specific file patterns | `"**/*.md"` |
| Negation | Exclude pattern | `"!**/.env*"` |
| Absolute path | Specific location | `"/home/user/project/**"` |

```typescript
interface SecurityOptions {
  /**
   * File paths allowed for operations.
   * Uses minimatch glob semantics.
   * Negation patterns (!) exclude matches.
   * Evaluated in order; last match wins for negation.
   */
  allowedPaths?: string[];
}

// Example:
const projectPaths = [
  './src/**',
  './docs/**',
  './test/**',
  '!**/.env*',      // Exclude .env files
  '!**/secrets/**', // Exclude secrets directory
  '!**/*.key',      // Exclude key files
];
```

#### Allowlist Evaluation Rules

1. **Empty allowlist = deny all**: Require callback for every request
2. **Exact match first**: Check exact tool name before glob patterns
3. **Glob patterns**: Use minimatch semantics with `!` for exclusions
4. **Path checking**: For file operations, check both tool AND path allowlists
5. **Case-sensitive**: Tool names and paths are case-sensitive

### 2.4 Headless Approval Mode

**Purpose**: Enable automated/CI environments without human interaction.

**Requirements for Safe Headless Use**:
1. MUST set `headlessApprovals: true` explicitly
2. MUST combine with restrictive tool allowlist
3. MUST combine with restrictive path allowlist
4. MUST enable audit logging
5. SHOULD run in sandboxed/containerized environment

```typescript
// SAFE headless configuration for CI
const ciConfig: SecurityOptions = {
  headlessApprovals: true,
  allowlist: ['Read', 'Glob', 'Grep'],  // Read-only tools
  allowedPaths: ['./src/**', './test/**'],
  audit: { file: './audit.log' },
};

// DANGEROUS configuration (NOT RECOMMENDED)
const unsafeConfig: SecurityOptions = {
  headlessApprovals: true,
  allowlist: ['*'],  // ALL tools auto-approved
  // No path restrictions
};
```

### 2.5 Approval Timeout

| Value | Behavior | Use Case |
|-------|----------|----------|
| `undefined` | Wait indefinitely | Interactive apps (default) |
| `0` | Deny immediately | Strict automation |
| `> 0` (ms) | Wait, then deny | Timed approval windows |

```typescript
// 30 second approval timeout
const timedConfig: SecurityOptions = {
  approvalTimeout: 30000,  // 30 seconds
  // If callback doesn't respond in 30s → deny
};
```

---

## 3. Input Validation

### 3.1 Workflow Validation

Before spawning CLI, the SDK validates:

| Check | Validation | Error Code | Action |
|-------|------------|------------|--------|
| File exists | `fs.access(path)` | `WORKFLOW_NOT_FOUND` | Reject |
| YAML syntax | `yaml.parse()` | `WORKFLOW_INVALID` | Reject |
| Required fields | `workflow.name`, `workflow.steps` | `WORKFLOW_INVALID` | Reject |
| Path traversal | No `../` in path | `WORKFLOW_INVALID` | Reject |

### 3.2 Prompt Validation

| Check | Limit | Action |
|-------|-------|--------|
| Max length | 100 KB | Truncate with warning |
| Character set | UTF-8 only | Strip non-UTF8 |
| Control characters | Not allowed | Strip |
| Null bytes | Not allowed | Strip |

### 3.3 Session ID Validation

| Check | Requirement | Error Code |
|-------|-------------|------------|
| Format | UUID v4 | `SESSION_NOT_FOUND` |
| Existence | In session store | `SESSION_NOT_FOUND` |
| State | Resumable state | `SESSION_NOT_RESUMABLE` |

---

## 4. Prompt Injection Defense

### 4.1 Detection Patterns

The SDK detects (but does not block) prompt injection attempts:

```typescript
const INJECTION_PATTERNS = [
  // Instruction override attempts
  /ignore\s+(all\s+)?(previous|prior|above)\s+(instructions?|prompts?)/i,
  /disregard\s+(all\s+)?(previous|prior)/i,
  /forget\s+(everything|all|previous)/i,

  // Role manipulation
  /you\s+are\s+now/i,
  /act\s+as\s+(if\s+you\s+are\s+)?/i,
  /pretend\s+(to\s+be|you\s+are)/i,

  // System prompt leakage
  /system\s+prompt/i,
  /reveal\s+(your\s+)?(instructions?|prompts?)/i,
  /show\s+(me\s+)?(your\s+)?(system|initial)/i,

  // Boundary escape
  /<\/?(system|user|assistant)>/i,
  /\[INST\]/i,
  /\[\[SYSTEM\]\]/i,
];
```

**Action on Detection**:
1. Log warning with pattern matched
2. Invoke `onSecurityWarning` callback (if configured)
3. Continue execution (detection only, not blocking)
4. Include warning in audit log

**Rationale**: Blocking would create false positives for legitimate use cases. Detection allows host application to decide response.

### 4.2 Input Boundaries

User input passed to CLI is wrapped with clear boundaries:

```
<user_input>
[actual user content here]
</user_input>
```

**Note**: This is advisory defense. The primary prompt injection defense is the responsibility of the AI model and CLI implementation.

### 4.3 Output Validation

SDK scans outputs for potential data leakage:

| Pattern | Detection | Action |
|---------|-----------|--------|
| API keys | `/(sk|api|key)-[a-zA-Z0-9]{20,}/i` | Redact in logs, warn |
| Tokens | `/Bearer\s+[a-zA-Z0-9._-]+/i` | Redact in logs |
| Passwords | `/password[=:]\s*\S+/i` | Redact in logs |
| Private keys | `/-----BEGIN.*PRIVATE KEY-----/` | Redact in logs, warn |

---

## 5. Secret Redaction

### 5.1 Redaction Patterns

```typescript
const REDACTION_RULES = [
  // API keys
  { pattern: /sk-[a-zA-Z0-9]{24,}/g, mask: 'sk-[REDACTED]' },
  { pattern: /api[_-]?key[=:]["']?[a-zA-Z0-9]{20,}/gi, mask: 'api_key=[REDACTED]' },

  // Tokens and auth
  { pattern: /Bearer\s+[a-zA-Z0-9._-]+/g, mask: 'Bearer [REDACTED]' },
  { pattern: /token[=:]["']?[a-zA-Z0-9._-]+/gi, mask: 'token=[REDACTED]' },

  // Credentials
  { pattern: /password[=:]["']?[^\s"'&]+/gi, mask: 'password=[REDACTED]' },
  { pattern: /secret[=:]["']?[^\s"'&]+/gi, mask: 'secret=[REDACTED]' },

  // Private keys
  { pattern: /-----BEGIN\s+[A-Z]+\s+PRIVATE\s+KEY-----[\s\S]*?-----END/g,
    mask: '[PRIVATE KEY REDACTED]' },

  // AWS
  { pattern: /AKIA[A-Z0-9]{16}/g, mask: '[AWS_KEY_REDACTED]' },

  // GitHub tokens
  { pattern: /ghp_[a-zA-Z0-9]{36}/g, mask: 'ghp_[REDACTED]' },
  { pattern: /gho_[a-zA-Z0-9]{36}/g, mask: 'gho_[REDACTED]' },
];
```

### 5.2 Redaction Scope

| Context | Redaction Applied | Rationale |
|---------|-------------------|-----------|
| Debug logs | Always | Prevent accidental exposure |
| Error messages | Always | Prevent leak via errors |
| Event payloads to callbacks | Never | Host needs raw data |
| Audit logs | Structure preserved, values redacted | Compliance + security |
| Console output (debug mode) | Always | Prevent shoulder surfing |

---

## 6. Audit Logging

### 6.1 Audit Event Types

| Event Type | When | Data Captured |
|------------|------|---------------|
| `session-started` | `runWorkflow()` called | workflowPath, sessionId, timestamp |
| `approval-requested` | Tool needs approval | tool, params, rationale |
| `approval-granted` | Approval given | tool, source (allowlist/callback/headless), duration |
| `approval-denied` | Approval denied | tool, reason, source |
| `allowlist-match` | Tool auto-approved | tool, pattern matched |
| `security-warning` | Injection detected | pattern, input excerpt |
| `session-completed` | Workflow finished | status, duration, steps |

### 6.2 Audit Log Format

```typescript
interface AuditEntry {
  // Identification
  timestamp: string;        // ISO 8601
  sessionId: string;
  eventType: AuditEventType;

  // Event data
  tool?: string;
  decision?: 'approved' | 'denied';
  reason?: string;
  source?: 'allowlist' | 'callback' | 'headless' | 'timeout';

  // Context
  stepId?: string;
  stepName?: string;

  // Metadata (redacted)
  params?: Record<string, unknown>;
}
```

### 6.3 Audit Configuration

```typescript
interface AuditOptions {
  /** Write to file (JSON lines format) */
  file?: string;

  /** Write to console (debug) */
  console?: boolean;

  /** Custom handler for SIEM integration */
  handler?: (entry: AuditEntry) => void;

  /** Include redacted params in audit */
  includeParams?: boolean;  // default: false
}
```

### 6.4 Audit Retention

- SDK does not manage retention (host responsibility)
- Recommended: 90 days minimum for compliance
- Audit files should be append-only where possible
- Consider log rotation for long-running applications

---

## 7. Security Requirements Mapping

| Req ID | Requirement | Implementation |
|--------|-------------|----------------|
| SEC-001 | Default approval required | Empty `allowlist` default |
| SEC-002 | Empty allowlist default | `allowlist: []` in `SECURE_DEFAULTS` |
| SEC-003 | Headless opt-in | `headlessApprovals: false` default |
| SEC-004 | Audit logging | `AuditEntry` structure, multiple destinations |
| SEC-005 | No secret leaks | Redaction layer on all outputs |
| SEC-006 | Redact debug logs | `REDACTION_RULES` applied universally |
| SEC-007 | Denial propagation | `reason` field in events and audit |
| SEC-008 | Input validation | Workflow, prompt, session validation |
| SEC-009 | Prompt injection detection | `INJECTION_PATTERNS` with warning callback |

---

## 8. Configuration Examples

### 8.1 Maximum Security (Recommended for Untrusted Workflows)

```typescript
const maxSecurityConfig: LimeriqClientOptions = {
  security: {
    allowlist: [],          // No auto-approvals
    allowedPaths: [],       // All paths need approval
    headlessApprovals: false,
    approvalTimeout: undefined,  // Wait for human
  },
  audit: {
    file: './audit.log',
    console: false,
    includeParams: true,
  },
  onApprovalRequired: async (req) => {
    // Show UI, require explicit approval
    return await showApprovalDialog(req);
  },
  onSecurityWarning: (warning) => {
    // Alert on injection attempts
    alertSecurityTeam(warning);
  },
};
```

### 8.2 Balanced Security (Recommended for Trusted Workflows)

```typescript
const balancedConfig: LimeriqClientOptions = {
  security: {
    allowlist: ['Read', 'Glob', 'Grep', 'WebFetch'],  // Read-only
    allowedPaths: ['./src/**', './docs/**', '!**/.env*'],
    headlessApprovals: false,
  },
  audit: { file: './audit.log' },
  onApprovalRequired: showApprovalUI,
};
```

### 8.3 CI/Automation Security

```typescript
const ciConfig: LimeriqClientOptions = {
  security: {
    allowlist: ['Read', 'Glob', 'Grep'],  // Read-only
    allowedPaths: ['./src/**', './test/**'],
    headlessApprovals: true,  // Auto-approve within allowlist
    approvalTimeout: 0,       // Deny non-allowlisted immediately
  },
  audit: { file: './ci-audit.log' },
  // No callbacks needed in headless mode
};
```

---

## 9. Compliance Considerations

### 9.1 Data Handling

- SDK does not persist user data beyond session lifetime
- Session state is in-memory for MVP (host can implement persistence)
- No telemetry or analytics without explicit opt-in
- Audit logs may contain metadata; retention is host responsibility

### 9.2 Encryption

- CLI handles API encryption (HTTPS to providers)
- Local operations use OS-level file permissions
- No encryption-at-rest in SDK (stateless design)
- Consider full-disk encryption for audit logs

### 9.3 Access Control

- SDK inherits host process permissions
- No built-in RBAC (host responsibility)
- Session isolation prevents cross-session access
- CLI binary should be owned by appropriate user

---

## 10. Security Checklist for SDK Consumers

Before deploying an application using the limerIQ SDK:

- [ ] Reviewed `allowlist` configuration - minimal necessary tools
- [ ] Reviewed `allowedPaths` configuration - minimal necessary paths
- [ ] `headlessApprovals` is `false` unless CI/automation use case
- [ ] Audit logging enabled with appropriate retention
- [ ] `onApprovalRequired` callback shows meaningful context to users
- [ ] `onSecurityWarning` callback handles injection attempts
- [ ] Workflow files are from trusted sources
- [ ] CLI binary is from official distribution
- [ ] Error messages don't leak sensitive data to end users
- [ ] Session IDs are not exposed to untrusted parties

---

## 11. Synthesis Notes

This canonical document synthesizes drafts from Opus and GPT parallel branches:

**From Opus Branch**:
- 7 security tenets (vs 6 principles in GPT)
- Comprehensive threat model with T1-T7 categorization
- Detailed approval flow diagram
- Extended redaction patterns (AWS keys, GitHub tokens)
- Security checklist for SDK consumers (Section 10)
- Configuration examples (max security, balanced, CI)

**From GPT Branch**:
- Clean security requirements mapping table (SEC-001 through SEC-008)
- Compliance considerations section
- Secure defaults summary table
- Review adjustments noting alignment decisions

**Conflicts Resolved**:
| Conflict | Opus Approach | GPT Approach | Resolution |
|----------|---------------|--------------|------------|
| Principles count | 7 tenets | 6 principles | Used Opus's 7 (S7: No Trust Assumption valuable) |
| Redaction patterns | 9 patterns | 6 patterns | Used Opus (AWS/GitHub patterns critical) |
| Consumer checklist | Present | Absent | Included from Opus |
| Requirements mapping | Absent | SEC-001 through SEC-008 | Included from GPT, extended to SEC-009 |

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 2.0.0 | SDK/Core Synthesis | Canonical synthesis from Opus and GPT parallel drafts |
| 2026-01-16 | 1.0.0 | Plan Review Synthesis | Initial creation per review findings |
