# IDEAS BACKLOG

**Status**: Optional enhancements beyond MVP scope
**Last Updated**: 2026-01-16

---

## Overview

Optional enhancement ideas for the limerIQ SDK. These items are **not required** for initial release but could improve developer experience, adoption, and product value. All items are SDK-only implementations unless noted.

---

## Prioritized Backlog

### Tier 1: Quick Wins (High Value, Low Effort)

| # | Idea | Value | Effort | Notes |
|---|------|-------|--------|-------|
| 1 | **Workflow Validation API** | High | Low | Expose `mcp__limeriq-validator__validate_workflow` via SDK method. Pre-flight check before execution. Prevents wasted time on malformed workflows. |
| 2 | **Security Preset Profiles** | High | Low | Pre-built security configurations: `strict` (deny all), `interactive` (prompt all), `permissive` (allowlist-based). Reduces boilerplate for common patterns. Includes headless approval presets for read-only/safe-tools scenarios. |
| 3 | **Workflow Timeout Configuration** | High | Low | Per-workflow and per-step timeout settings. Auto-cancel if exceeded. Prevents runaway workflows in production apps. |
| 4 | **SDK Error Taxonomy & Retry Guidance** | High | Low | Consistent error codes for spawn/protocol/timeout failures. Built-in retry logic with configurable count and backoff strategy. Critical for embedded app reliability. |

### Tier 2: High Impact (High Value, Medium Effort)

| # | Idea | Value | Effort | Notes |
|---|------|-------|--------|-------|
| 5 | **Graceful Cancellation with Cleanup** | High | Medium | Cancel running workflow with proper cleanup: kill child process, emit cancellation event, clean up temp files. Essential for good UX. |
| 6 | **Session Persistence & Resume** | High | Medium | Export/import session state for persistence across app restarts. Store session IDs and metadata in configurable location. Enables "resume where you left off" UX. Key differentiator for desktop apps. |
| 7 | **Health Check & Version Compatibility** | High | Medium | Verify CLI is responsive, check system requirements (Node version, Claude auth). Warn on CLI/SDK version mismatch. Output supported protocol/version. Diagnostic helper for troubleshooting. |
| 8 | **Embedded CLI Auto-Discovery** | High | Medium | Locate `limeriq` binary automatically across Electron/CLI environments. Include override path option. Reduces setup friction. |
| 9 | **Sandbox Permission Profiles** | High | Medium | Configurable permission tiers beyond presets: custom allowlists, workspace-scoped permissions, environment-based policies. |

### Tier 3: Medium Impact (Medium Value, Low-Medium Effort)

| # | Idea | Value | Effort | Notes |
|---|------|-------|--------|-------|
| 10 | **Structured Logging Adapter** | Medium | Low | Unify stdout/stderr and SDK events into single JSON log stream. Simplifies debugging and log aggregation. |
| 11 | **Telemetry Hooks** | Medium | Low | Optional callbacks for usage analytics: workflow starts, completions, errors, duration. Opt-in, privacy-respecting. Includes example toggle for enterprise compliance. |
| 12 | **Progress Estimation / ETA** | Medium | Medium | Track step progress, estimate completion time based on workflow structure. Helps UI show meaningful progress bars vs indeterminate spinners. |
| 13 | **Event Replay Buffer** | Medium | Medium | Buffer events for late subscribers. Improves UI reliability when attaching after workflow start. |
| 14 | **Interactive UI Helper Package** | Medium | Medium | `@limeriq/sdk-ui-helpers` - Mapping utilities for prompts/approvals (no UI components). Simplifies building approval dialogs. |
| 15 | **Workflow Output Caching** | Medium | Medium | Cache completed workflow outputs by hash of inputs. Skip re-execution for identical requests. Useful for deterministic workflows. |
| 16 | **Diagnostics Bundle Export** | Medium | Medium | Package logs, env info, and protocol trace for support tickets. One-click troubleshooting helper. |
| 17 | **Plugin/Middleware Architecture** | Medium | Medium | Allow intercepting/transforming events before delivery. Logging plugins, analytics plugins, custom transformers. Extensibility pattern. |

### Tier 4: Future Considerations (Medium-Low Value, High Effort)

| # | Idea | Value | Effort | Notes |
|---|------|-------|--------|-------|
| 18 | **Multi-Workflow Queue Runner** | Medium | High | Run multiple workflows sequentially or concurrently from single SDK instance. Manage queue, concurrency limits, shared resources. Power-user feature for automation scenarios. |

---

## Value/Effort Matrix

```
                    LOW EFFORT              MEDIUM EFFORT           HIGH EFFORT
HIGH VALUE     [1] Validation API        [5] Cancellation
               [2] Security Presets      [6] Session Persist
               [3] Timeouts              [7] Health Check
               [4] Error/Retry           [8] CLI Discovery
                                         [9] Permission Profiles

MEDIUM VALUE   [10] Logging Adapter      [12] Progress/ETA        [18] Multi-Workflow
               [11] Telemetry            [13] Event Replay
                                         [14] UI Helpers
                                         [15] Output Cache
                                         [16] Diagnostics
                                         [17] Plugins

LOW VALUE                                                          (none identified)
```

---

## Recommendation Summary

**Quick Wins (consider for SDK v1.1)**:
- Items 1-4: Minimal effort, immediate developer value
- Can ship shortly after MVP validation

**High Impact Investments**:
- Items 5-6: Essential for production-quality desktop apps
- Item 7-8: Reduces support burden and setup friction

**Defer Until Demand**:
- Item 18: Complex, niche use case - wait for user requests
- Item 17: Plugin architecture should follow adoption feedback

---

## Notes

- All items are SDK-only (no core CLI changes required unless noted)
- Value assessed for P0 (Enterprise) and P1 (Internal) personas
- Effort assumes existing StreamProtocol and OrchestratorClient patterns
- Synthesized from parallel analysis by Opus and GPT-5.2 models

---

## Review Adjustments (2026-01-16)

- Confirmed Item #6 (Session Persistence) is post-MVP per DEC-003
- Confirmed all 18 items remain optional/non-committed scope
- No content changes required; document aligned with review findings
