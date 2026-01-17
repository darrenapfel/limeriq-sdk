# Decisions Log

## Intent + Scope Synthesis (2026-01-16T09:30:55Z)
**Decision**: Use Opus draft as the baseline for detailed acceptance criteria and security defaults, and GPT draft for tighter MVP scope, open questions, and compatibility focus.
**Alternatives**:
- Use Opus draft verbatim (more detail, but weaker on CLI path/compatibility clarity).
- Use GPT draft verbatim (concise, but lacks acceptance criteria depth).
**Rationale**: Combining the detailed story acceptance criteria with explicit scope boundaries and compatibility requirements produces a more testable and implementation-ready plan.
**Implications**: Canonical docs now include P0/P1 stories for CLI path configuration and SDK/CLI compatibility checks to reduce deployment risk.

## 2026-01-16: Spec + Tests Synthesis Strategy

**Context**: Two parallel branches (Opus and GPT) created draft ACCEPTANCE_TESTS.md and TEST_PLAN.md. Needed to synthesize into canonical versions.

**Decision**: Use Opus structure as foundation, integrate GPT clarity

**Alternatives Evaluated**:
1. **Use Opus as-is** - Most detailed but verbose in places
2. **Use GPT as-is** - Concise but missing test steps/criteria detail
3. **Synthesize both** (chosen) - Best of both: detailed structure + clear descriptions

**Rationale**:
- Opus provided comprehensive test steps, preconditions, and pass criteria
- GPT provided cleaner one-liner summaries useful for quick reference
- Combined approach maintains rigor while improving readability

**Key Synthesis Choices**:
- Reorganized test IDs from 18+cross-references to clean 21-test sequence
- Split some Opus tests into distinct cases (e.g., AT-001/AT-002 for path validation vs PATH resolution)
- Added traceability matrix to both ACCEPTANCE_TESTS.md and TEST_PLAN.md
- Derived formal requirements from acceptance criteria for PRD
- Standardized quality gates across both documents

**Future Implications**:
- Sprint planning should reference acceptance test IDs (AT-001 through AT-021)
- Test implementation should follow TEST_PLAN structure (unit → integration → e2e → manual)
- Requirements in PRD now traceable through full test pipeline

## Architecture + Dependencies Synthesis (2026-01-16T09:58:41Z)
**Decision**: Use Opus draft as the structural base (component breakdown, risk register breadth, dependency scaffolding) and layer GPT draft focus on sequencing, backpressure, and lifecycle guarantees.
**Alternatives**:
- Use Opus draft verbatim (comprehensive but verbose and missing some sequencing emphasis).
- Use GPT draft verbatim (concise but thinner on system context and dependency scaffolding).
**Rationale**: The combined document preserves the richer architecture/dependency detail while adding operational rigor around event ordering, bounded buffering, and lifecycle guarantees.
**Implications**: Canonical architecture highlights monotonic sequencing and bounded buffers as core reliability controls; dependencies emphasize zero-runtime-deps default with optional parity packages when needed.
