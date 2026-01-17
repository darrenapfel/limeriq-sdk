# Project State: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Project Type

**Classification**: New SDK Package (building on existing CLI infrastructure)

**Nature**: This is a new SDK (`@limeriq/sdk`) that wraps the existing limerIQ CLI. The CLI and its StreamProtocol are mature and frozen. The SDK is greenfield code with well-defined interfaces.

## Initial State

### What Exists (Dependencies)

| Component | Status | Location |
|-----------|--------|----------|
| limerIQ CLI | Production-ready | `src/cli/` |
| StreamProtocol v1.0.0 | Frozen | `src/core/streaming/StreamProtocol.ts` |
| StdioClientTransport | Production-ready | `src/cli/transport/StdioClientTransport.ts` |
| OrchestratorClient (reference) | Production-ready | `src/extension/OrchestratorClient.ts` |
| Workflow execution engine | Production-ready | `src/executor/` |
| Permission system | Production-ready | `src/cli/hooks/PermissionHandler.ts` |

### What Must Be Built

| Component | Priority | Effort |
|-----------|----------|--------|
| `@limeriq/sdk` npm package | P0 | Medium |
| LimeriqClient public API | P0 | Medium |
| Event routing and callbacks | P0 | Medium |
| Security policy enforcement | P0 | Low |
| Session management | P0 | Medium |
| CLI reference app | P1 | Low |
| Electron reference app | P1 | Medium |
| Documentation | P1-P2 | Low |

## Constraints

### Technical Constraints

1. **StreamProtocol is FROZEN**: No modifications to `src/core/streaming/StreamProtocol.ts`
2. **Node.js 22.5+ required**: For built-in SQLite (if persistent sessions added)
3. **CLI prompts via stdin**: Must use stdin, not command args (large prompt support)
4. **Zero runtime dependencies**: MVP uses only Node core modules

### Scope Constraints

1. **SDK-only MVP**: No core CLI changes for initial release
2. **Node.js/TypeScript first**: No browser or multi-language support
3. **Local execution only**: No cloud/SaaS hosting
4. **Execution only**: No workflow authoring/editing features

### Process Constraints

1. **Existing codebase patterns**: Follow established coding conventions
2. **Build process**: Must integrate with existing `npm run build:install`
3. **Testing**: Use RobustTestRunner framework where applicable

## Assumptions

### Validated Assumptions

| Assumption | Validation Status | Evidence |
|------------|-------------------|----------|
| StreamProtocol has all needed events | Validated | Protocol audit complete |
| CLI supports stdio mode | Validated | `--stdio` flag exists |
| CLI supports session resume | Validated | `--session-id` flag exists |
| Approval/question messages in protocol | Validated | Messages defined in StreamProtocol |

### Unvalidated Assumptions (To Verify During Implementation)

| Assumption | Risk if False | Verification Plan |
|------------|---------------|-------------------|
| CLI `--version` returns parseable string | Low | Test during binary locator implementation |
| Stdio works consistently across platforms | Medium | Cross-platform test matrix |
| Resume flag preserves full session state | Medium | Integration test during session manager |

## Key Constraints Summary

### Must Preserve

- StreamProtocol v1.0.0 compatibility
- Existing CLI behavior and arguments
- Security model (explicit approvals)
- Event ordering guarantees

### Can Change

- SDK public API design (greenfield)
- Reference app implementations (greenfield)
- Documentation structure (greenfield)
- Test organization for SDK

### Cannot Change

- StreamProtocol message types
- CLI internal behavior
- VSCode extension integration points

## Prerequisite Readiness

| Prerequisite | Status | Notes |
|--------------|--------|-------|
| Node.js 22.5+ | **Ready** | Required for built-in SQLite |
| limerIQ CLI | **Ready** | Must be installed globally or at explicit path |
| npm registry | **Ready** | Standard npm publish workflow |
| SQLite | **Ready** | Built-in to Node 22.5+ |
| Platform support | **Ready** | macOS/Linux supported |

**Blockers**: None. All prerequisites are ready for development.

See [PREREQS.md](./PREREQS.md) for full verification steps.

## Risk Summary

| Risk Level | Count | Examples |
|------------|-------|----------|
| Critical | 0 | None (SDK-only approach mitigates) |
| High | 2 | Security misconfiguration, secret leaks |
| Medium | 5 | Version skew, session resume, packaging |
| Low | 2 | Platform stdio, backpressure |

See PRD.md and ARCHITECTURE.md for full risk register.

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Plan Review Synthesis | Initial creation |
