# Key Learnings

## Intent + Scope Synthesis (2026-01-16T09:30:55Z)
- Treat CLI binary discovery and SDK/CLI compatibility checks as first-class requirements; omitting them creates early integration blockers for embedded apps.
- Pair concise scope/MVP statements with detailed acceptance criteria to keep planning documents both actionable and testable.

## Architecture + Dependencies Synthesis (2026-01-16T09:58:41Z)
- Monotonic sequencing plus bounded replay buffers is the simplest reliable strategy to prevent duplicate or missing events during resume and long-running streams.
- A zero-runtime-dependency SDK materially reduces supply-chain risk; optional parity dependencies should be explicit and justified.
