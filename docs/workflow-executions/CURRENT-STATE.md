# Current State

## Intent Intake (2026-01-16T08:39:32Z)
**Status**: completed
**Step**: Requirements gathering for limeriq SDK/Harness plan

### What Was Captured

**Goal**: Production-ready plan + implementation for SDK enabling app developers to embed limeriq CLI in CLI tools, Electron apps, and desktop applications.

**Target Users** (prioritized):
1. Enterprise developers embedding limeriq in their products
2. Internal limeriq team building tools/apps
3. Community/OSS developers building integrations

**Timeline**:
- Production-ready in ~2-3 months
- MVP checkpoint along the way (target: 4-6 weeks)

**Prior Art**:
- VSCode extension (`src/extension/OrchestratorClient.ts`) is the only current integration
- Uses child process spawning + StdioClientTransport + StreamProtocol
- Good foundation but tightly coupled to VSCode APIs

**5-Phase Roadmap Required**:
1. Harness spec (input/output contract + lifecycle + event model)
2. SDK wrapper (Node first; encapsulate CLI spawn + stdio + sessions + approvals)
3. Harness skill (teach agents how to run/operate limeriq as a harness)
4. Example apps (CLI + Electron reference app)
5. Security defaults (permissions, allowlists, headless policy, safe defaults)

**Key Requirements**:
- SDK-only vs core changes matrix (explicit classification per phase)
- Permission/approval strategy for embedded apps
- Interactive step surfacing to app UIs
- Competitive parallel planning for complex decisions
- Prefer top/bottom tier models (avoid middle-tier)
- Use existing components, minimize core changes
- Include optional deep research prompt

**Deliverables** (15+ docs):
- PRD, USER_STORIES, ACCEPTANCE_TESTS, TEST_PLAN
- ARCHITECTURE, DEPENDENCIES
- PROJECT_STATE, PROGRESS, DECISIONS, FOUNDATION_PACKET
- PLAN_GAPS, PLAN_MANIFEST
- SDK_VS_CORE_MATRIX, HARNESS_API_CONTRACT, SECURITY_POLICY, HARNESS_PLAN

### Key Insights from Prior Art Review

The existing `OrchestratorClient.ts` reveals:
- **Transport**: `StdioClientTransport` handles stdio communication
- **Protocol**: `StreamProtocol` defines message types (BackendMessage, FrontendMessage)
- **Lifecycle**: start/stop/dispose pattern
- **Messages**: StartWorkflow, StopWorkflow, SendInput, RequestState, ToolAction, UserInputResponse
- **VSCode coupling**: Uses `vscode.OutputChannel`, VSCode-specific settings

**SDK opportunity**: Extract core patterns, remove VSCode dependencies, add proper TypeScript types and event emitters.

### Next Steps
- Proceed to deep research phase (user requested)
- Document competitive analysis and design options
- Build foundation packet for subsequent planning steps

---

## Discovery (New Product) (2026-01-16)
**Status**: completed
**Step**: discover_new

### Confirmed Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Package distribution | **A: Standalone npm** (`@limeriq/sdk`) | Clean separation, independent versioning, smaller install footprint |
| Interactive UI abstraction | **B: Abstract callbacks** | `onQuestion()`, `onApproval()`, `onProgress()` etc. - consumers implement UI |
| Security posture | **C: Configurable, locked-down default** | Matches existing `LIMERIQ_HEADLESS_APPROVALS` pattern |

### Key Findings

**Architecture**: The SDK extracts and generalizes the proven OrchestratorClient pattern (559 LOC) from the VSCode extension. It wraps CLI process spawning via `child_process.spawn`, communicates over stdio using the FROZEN StreamProtocol v1.0.0 (27+ message types), and exposes abstract callbacks for UI events.

**Core Contract**:
- Input: workflow path, prompt, options (model override, variables, env files, working directory)
- Output: streaming events via callbacks (messages, approvals, questions, progress, completion)
- Lifecycle: start → running → (pause/resume) → complete/failed/stopped

**SDK-Only Implementation** (no core changes required):
- `@limeriq/sdk` npm package with TypeScript types
- `LimeriqClient` class wrapping CLI spawn + stdio transport
- Abstract callback interface: `onMessage`, `onApproval`, `onQuestion`, `onProgress`, `onComplete`, `onError`
- Session management (sessionId persistence for resume)
- Configurable security via `headlessApprovals` option (default: locked-down)

**Existing Infrastructure Leveraged**:
- StreamProtocol (FROZEN) - stable message contract
- StdioClientTransport pattern - proven serialization
- LIMERIQ_HEADLESS_APPROVALS - headless policy mechanism
- Provider-native approvals (Claude/Codex/Gemini) - unchanged

### Non-Goals

1. Browser SDK - SDK targets Node.js environments only
2. New StreamProtocol messages - Protocol is FROZEN
3. Core CLI modifications - SDK wraps CLI as-is
4. Built-in UI components - SDK provides callbacks only
5. Workflow authoring/editing - SDK is execution-only
6. MCP server integration - SDK uses CLI directly
7. Multi-language SDKs - Node.js/TypeScript first
8. Cloud/SaaS deployment - SDK targets local/desktop execution

### Open Questions

1. CLI discovery: Auto-detect installation path or require explicit config?
2. Version compatibility: How to handle SDK/CLI version mismatches?
3. Bundling for Electron: Include packaging instructions?
4. Streaming backpressure: Implement flow control?
5. Telemetry opt-in: Support optional usage telemetry?
6. Error recovery: Expose retry/resume APIs beyond session resume?

## Intent + Scope Synthesis (2026-01-16T09:30:55Z)
**Status**: completed
**Files added/modified**:
- docs/project/PRD.md - Canonical PRD synthesized from parallel drafts.
- docs/project/USER_STORIES.md - Canonical, prioritized user stories with unique IDs.
- docs/workflow-executions/CURRENT-STATE.md - Captured integration outcome.
- docs/workflow-executions/DECISIONS-LOG.md - Logged synthesis strategy and choices.
- docs/workflow-executions/KEY-LEARNINGS.md - Captured integration insights.
- docs/workflow-executions/PATTERNS.md - Added reusable synthesis pattern.
**What changed**: Consolidated Opus and GPT drafts into unified PRD and user stories, tightened scope/MVP, and clarified security and compatibility requirements.
**Next steps**: Draft remaining planning docs (ACCEPTANCE_TESTS, ARCHITECTURE, SDK_VS_CORE_MATRIX, SECURITY_POLICY, HARNESS_API_CONTRACT).

## Spec + Tests Synthesis (2026-01-16T09:42:39.815Z)
**Status**: completed
**Files added/modified**:
- `docs/project/ACCEPTANCE_TESTS.md` - Canonical acceptance tests (21 tests, 13 P0, 6 P1, 2 P2)
- `docs/project/TEST_PLAN.md` - Comprehensive test plan (137 total test cases)
- `docs/project/PRD.md` - Added Requirements section (17 FR, 10 NFR, 7 SEC, 5 OBS)
**What changed**:
- Synthesized Opus and GPT drafts into canonical test documentation
- Resolved duplicate test IDs by reorganizing numbering
- Added traceability matrix linking all tests to user stories
- Expanded PRD with formal requirements derived from acceptance criteria
**Integration approach**: Used Opus's detailed structure as base, incorporated GPT's concise descriptions for clarity
**Next steps**: Use canonical documents for sprint planning and implementation

## Architecture + Risks Synthesis (2026-01-16T09:58:41Z)
**Status**: completed
**Files added/modified**:
- docs/project/ARCHITECTURE.md - Canonical SDK architecture with NFRs and risk register.
- docs/project/DEPENDENCIES.md - Canonical dependency inventory and tooling plan.
- docs/workflow-executions/CURRENT-STATE.md - Recorded synthesis outcome.
- docs/workflow-executions/DECISIONS-LOG.md - Logged architecture/dependency synthesis strategy.
- docs/workflow-executions/KEY-LEARNINGS.md - Captured synthesis learnings.
**What changed**: Consolidated Opus and GPT architecture/dependency drafts into canonical documents, emphasizing SDK-only MVP, event sequencing, bounded buffering, and secure-by-default approvals.
**Next steps**: Draft remaining planning docs (SECURITY_POLICY, SDK_VS_CORE_MATRIX, HARNESS_API_CONTRACT, HARNESS_PLAN).

## Backlog Synthesis (2026-01-16T10:05:11Z)
**Status**: completed
**Files added/modified**:
- docs/project/IDEAS_BACKLOG.md - Canonical optional ideas backlog (18 prioritized items)
**What changed**:
- Synthesized Opus and GPT backlog drafts into single prioritized list
- Removed duplicates (6 merged pairs identified)
- Organized into 4 tiers by value/effort
- Created value/effort matrix visualization
- All items marked as optional/non-committed scope
**Integration approach**: Identified conceptually similar items across drafts (security presets, session persistence, multi-workflow, health checks, telemetry, error handling), merged into unified entries, de-duplicated numbering, and prioritized by quick wins vs deferred items
**Next steps**: Continue with remaining planning docs (SECURITY_POLICY, SDK_VS_CORE_MATRIX, HARNESS_API_CONTRACT, HARNESS_PLAN)

## Plan Consistency Audit (2026-01-16T10:09:05Z)
**Status**: completed
**Files added/modified**:
- docs/project/PLAN_GAPS.md - Comprehensive gap analysis across all plan documents
**What changed**:
- Cross-referenced PRD, USER_STORIES, ACCEPTANCE_TESTS, TEST_PLAN, ARCHITECTURE, DEPENDENCIES, IDEAS_BACKLOG, MARKET_RESEARCH
- Identified 14 critical/should-resolve gaps before implementation
- Found 3 missing documents referenced in PRD (SDK_VS_CORE_MATRIX, HARNESS_API_CONTRACT, SECURITY_POLICY)
- Identified MVP scope ambiguity (reference apps P0 vs P1)
- Found session persistence scope needs clarification
- Documented 6 unresolved PRD open questions
- Identified 5 ARCHITECTURE risks not in PRD
- Created prioritized recommendations for resolution

**Key Gaps Found**:
1. **Missing Documents**: SDK_VS_CORE_MATRIX.md, HARNESS_API_CONTRACT.md, SECURITY_POLICY.md do not exist
2. **Scope Conflict**: PRD implies reference apps in MVP, USER_STORIES classifies them as P1
3. **Session Persistence Ambiguity**: "Minimal" not defined vs full persistence
4. **Risk Register Mismatch**: ARCHITECTURE has 10 risks, PRD has only 4
5. **Component Naming Inconsistency**: Names differ across ARCHITECTURE, DEPENDENCIES, TEST_PLAN
6. **Market Research Gaps**: Prompt injection and RBAC not addressed in security requirements

**Next steps**: Create missing documents (SDK_VS_CORE_MATRIX, HARNESS_API_CONTRACT, SECURITY_POLICY), resolve scope conflicts, standardize naming

## Plan Review Synthesis (2026-01-16T10:25:40Z)
**Status**: completed
**Files added/modified**:
- `docs/project/SDK_VS_CORE_MATRIX.md` - NEW: SDK-only vs core change classification (52 features, 51 SDK-only + 1 SDK+CONFIG)
- `docs/project/HARNESS_API_CONTRACT.md` - NEW: Input/output contract, event model, callbacks, lifecycle states
- `docs/project/SECURITY_POLICY.md` - NEW: Approval strategy, allowlists, headless mode, prompt injection defense
- `docs/project/PROJECT_STATE.md` - NEW: Initial state, constraints, assumptions
- `docs/project/PROGRESS.md` - NEW: Milestones, iteration roadmap, sprint planning
- `docs/project/DECISIONS.md` - NEW: 10 decisions, reconciliation log, assumptions register
- `docs/project/FOUNDATION_PACKET.md` - NEW: Executive summary, handoff index
- `docs/project/PRD.md` - UPDATED: Added 5 missing risks (R-005, R-007, R-008, R-009, R-010)
- `docs/project/DEPENDENCIES.md` - UPDATED: Added Playwright, Electron, electron-builder

**Review Synthesis Summary**:
- Opus review found: 3 missing docs, MVP scope conflict, session persistence ambiguity, 5 missing PRD risks, prompt injection not tested, security phase sequencing issue
- GPT review found: Same missing docs, protocol/contract mismatches, dependencies missing Playwright/Electron, input validation gap

**Key Decisions Made**:
- DEC-001: SDK-only MVP (validated - 52 features, none require core changes)
- DEC-002: Reference apps are P1 (post-MVP)
- DEC-003: Session persistence is in-memory for MVP
- DEC-004: Allowlist format defined (tool names + globs)
- DEC-005: Approval timeout defaults to wait indefinitely
- DEC-006: Security integrated from Phase 2, not just Phase 5
- DEC-007: Checkpoint = step completion boundary
- DEC-008: Added SEC-008 for input validation
- DEC-009: ARCHITECTURE.md component names are canonical
- DEC-010: Zero runtime dependencies for MVP

**Conflicts Resolved**:
1. PRD MVP vs USER_STORIES P1 (reference apps) → USER_STORIES retained
2. "Minimal" persistence undefined → Defined as in-memory
3. Component naming inconsistent → ARCHITECTURE names canonical
4. Security in Phase 5 only → Integrated from Phase 2

**Plan Status**: Complete and ready for implementation handoff

## SDK vs Core Synthesis (2026-01-16T10:44:55Z)
**Status**: completed
**Files modified**:
- `docs/project/SDK_VS_CORE_MATRIX.md` - Updated to v2.0.0 CANONICAL (synthesized from Opus + GPT drafts)
- `docs/project/HARNESS_API_CONTRACT.md` - Updated to v2.0.0 CANONICAL (synthesized from Opus + GPT drafts)
- `docs/project/SECURITY_POLICY.md` - Updated to v2.0.0 CANONICAL (synthesized from Opus + GPT drafts)

**What changed**:
- Synthesized comprehensive parallel drafts from Opus and GPT branches into canonical documents
- All three documents now marked as CANONICAL v2.0.0
- Explicit conflict resolution documented in Synthesis Notes sections

**Synthesis Approach**:
1. Read all 6 draft files from both worktrees
2. Compared approaches, identified conflicts
3. Chose more comprehensive/precise option for each conflict
4. Merged unique contributions from both branches
5. Added explicit Synthesis Notes documenting decisions

**Key Conflicts Resolved**:

| Document | Conflict | Opus | GPT | Resolution |
|----------|----------|------|-----|------------|
| SDK_VS_CORE_MATRIX | Feature count | 48 | 31 | Used Opus's granular breakdown (52 after merge) |
| SDK_VS_CORE_MATRIX | Classification levels | 4-level | 2-level | Used Opus's 4-level (more precise) |
| HARNESS_API_CONTRACT | Event types | 16 types | 14 types | Used Opus (tool-use/result events valuable) |
| HARNESS_API_CONTRACT | Error codes | 13 codes | 9 codes | Used Opus (CLI_VERSION_MISMATCH important) |
| SECURITY_POLICY | Principles count | 7 tenets | 6 principles | Used Opus's 7 (S7: No Trust Assumption valuable) |
| SECURITY_POLICY | Redaction patterns | 9 patterns | 6 patterns | Used Opus (AWS/GitHub patterns critical) |

**Unified Conclusions**:
- Both branches confirmed: 100% SDK-only MVP viable (zero core changes)
- Both branches aligned on: secure-by-default, callback-driven, event-sourced design
- Combined feature count: 52 features analyzed (all SDK-only)
- Combined examples: 6 usage examples (basic, security, interactive, resume, Electron, CI)

**Next steps**: Use canonical documents for final plan packaging and implementation

## Harness Plan (2026-01-16T10:57:20Z)
**Status**: completed
**Files added**:
- `docs/project/HARNESS_PLAN.md` - Complete 5-phase implementation roadmap

**What changed**:
- Created comprehensive HARNESS_PLAN.md synthesizing all planning documents
- Defined 5 phases with objectives, deliverables, dependencies, risks, and acceptance criteria
- Phase 1: Harness Specification (12 features, 1-2 weeks)
- Phase 2: SDK Wrapper Implementation (18 features, 2-3 weeks)
- Phase 3: Harness Skill (6 features, 1 week)
- Phase 4: Example Applications (7 features, 1-2 weeks)
- Phase 5: Security Defaults (9 features, 1 week MVP)
- Included SDK vs Core classification for all 52 features (100% SDK-only)
- Documented implementation order and dependency graph
- Defined MVP scope (Phases 1, 2, + Security defaults from Phase 5)
- Added interactive steps UI surfacing strategy
- Included security requirements mapping (SEC-001 through SEC-009)

**Key Document References**:
- SDK_VS_CORE_MATRIX.md: Feature classification source
- HARNESS_API_CONTRACT.md: API contract and event model
- SECURITY_POLICY.md: Security requirements and approval flow
- FOUNDATION_PACKET.md: Project context and constraints

**Next steps**: Implementation can begin using the complete planning document set

## Pre-Handoff Audit (2026-01-16T11:01:58Z)
**Status**: completed
**Files added/modified**:
- `docs/project/PREREQS.md` - NEW: Required services, secrets, dev prerequisites, verification steps
- `docs/project/HANDOFF_PROMPT.md` - NEW: Builder instructions with prereq and E2E requirements
- `docs/project/TEST_PLAN.md` - UPDATED: Added "Test Policy" section with E2E requirements (DEC-011, DEC-012)
- `docs/project/FOUNDATION_PACKET.md` - UPDATED: Added PREREQS.md reference, HANDOFF_PROMPT.md, test policy summary
- `docs/project/DECISIONS.md` - UPDATED: Added DEC-011 (E2E required), DEC-012 (prereqs before build)
- `docs/project/PROJECT_STATE.md` - UPDATED: Added prereq readiness status section
- `docs/project/PROGRESS.md` - UPDATED: Added prereq status and blockers section

**What changed**:
- Created PREREQS.md documenting all prerequisites with verification steps
- Added Test Policy section to TEST_PLAN.md enforcing E2E by default
- Created HANDOFF_PROMPT.md as builder onboarding guide
- Updated all project management docs with prereq status
- Added 2 new decisions (DEC-011, DEC-012) for E2E and prereq requirements
- Updated handoff checklist in FOUNDATION_PACKET.md

**Audit Verification**:
| Requirement | Status |
|-------------|--------|
| PREREQS.md exists and complete | PASS |
| TEST_PLAN.md has Test Policy section | PASS |
| FOUNDATION_PACKET.md references PREREQS.md | PASS |
| FOUNDATION_PACKET.md has test policy summary | PASS |
| DECISIONS.md has E2E and prereq decisions | PASS |
| PROJECT_STATE.md has prereq status | PASS |
| PROGRESS.md has prereq status and blockers | PASS |
| HANDOFF_PROMPT.md says read PREREQS.md first | PASS |
| HANDOFF_PROMPT.md says E2E required | PASS |

**Next steps**: Ready for handoff decision - proceed to builder or stop with summary

---

## Workflow Complete (2026-01-16T21:11:49Z)
**Status**: COMPLETED - All 39 steps executed successfully

**Deliverables Summary**:
- **19 comprehensive planning documents** across PRD, requirements, testing, architecture, and security
- **15 user stories** with acceptance criteria and prioritization (7 P0, 6 P1, 2 P2)
- **21 acceptance tests** with traceability to user stories
- **137 total test cases** across unit, integration, E2E, security, and UX
- **5-phase implementation roadmap** with dependency mapping and 52 features classified as 100% SDK-only
- **Security policy** with approval strategy, allowlists, and headless mode defaults
- **API contract** with input/output specifications and event model
- **Foundation packet** with executive summary and handoff index
- **Prerequisite validation** with verification steps
- **Handoff prompt** with builder onboarding instructions

**Key Files Created/Modified**:
- docs/project/PRD.md
- docs/project/USER_STORIES.md
- docs/project/ACCEPTANCE_TESTS.md
- docs/project/TEST_PLAN.md
- docs/project/ARCHITECTURE.md
- docs/project/DEPENDENCIES.md
- docs/project/SDK_VS_CORE_MATRIX.md
- docs/project/HARNESS_API_CONTRACT.md
- docs/project/SECURITY_POLICY.md
- docs/project/HARNESS_PLAN.md
- docs/project/PROJECT_STATE.md
- docs/project/PROGRESS.md
- docs/project/DECISIONS.md
- docs/project/FOUNDATION_PACKET.md
- docs/project/PREREQS.md
- docs/project/HANDOFF_PROMPT.md
- docs/project/IDEAS_BACKLOG.md
- docs/project/MARKET_RESEARCH.md
- docs/project/PLAN_GAPS.md
- docs/project/PLAN_MANIFEST.json

**Critical Decisions**:
- **DEC-001**: SDK-only MVP with zero core changes required
- **DEC-006**: Security integrated from Phase 2 (not just Phase 5)
- **DEC-011**: E2E testing required by default
- **DEC-012**: Prerequisites must be verified before build

**Next Steps**:
Plan ready for implementation. Choose builder workflow to begin SDK development using HANDOFF_PROMPT.md as onboarding guide.
