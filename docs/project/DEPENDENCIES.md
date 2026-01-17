# Dependencies

## Internal References (Existing in Repo)
- `src/extension/OrchestratorClient.ts` - reference implementation to extract into SDK patterns.
- `src/core/streaming/StreamProtocol.ts` - StreamProtocol v1.0.0 types and message definitions.
- `src/cli/transport/StdioClientTransport.ts` - JSON-over-stdio framing used by CLI.
- `src/cli/transport/StdioTransport.ts` - base transport utilities.
- `src/cli/orchestrator-cli.ts` - CLI entrypoint and argument contract.
- `src/cli/transport/__tests__/StdioClientTransport.test.ts` - transport tests to mirror for SDK coverage.

## Proposed SDK Modules (New Package)
- `sdk/client/LimeriqClient` - public SDK entrypoint and lifecycle control.
- `sdk/session/SessionManager` - session persistence, replay buffer, resume logic.
- `sdk/events/EventRouter` - protocol-to-callback mapping and sequencing.
- `sdk/approvals/ApprovalPolicy` - allowlist evaluation and approval gating.
- `sdk/compat/VersionGuard` - SDK/CLI compatibility checks and warnings.
- `sdk/binary/BinaryLocator` - binary path resolution and validation.
- `sdk/validation/InputValidator` - workflow path and option validation.
- `sdk/transport/StdioTransport` - stdio transport and framing.
- `sdk/protocol/StreamProtocol` - shared protocol types and codecs.

## External Runtime Requirements
- Node.js >= 22.5.0
- Node built-ins: `child_process`, `fs`, `path`, `os`, `events`, `readline`, `stream`

## Runtime Dependencies
- None for MVP (zero third-party runtime dependencies).
- Optional for parity with existing CLI behavior (if needed):
  - `minimatch` for allowlist glob semantics
  - `dotenv` for env file loading
  - `uuid` for session identifiers

## Development Dependencies (Proposed)
- `typescript` (type checking and compilation)
- `@types/node` (Node type definitions)
- `vitest` (unit/integration tests)
- `@vitest/coverage-v8` (coverage reports)
- `tsup` or `esbuild` (bundling)
- `eslint` and `prettier` (linting/formatting)
- `typedoc` (API docs)
- `playwright` (E2E tests for CLI and Electron reference apps)
- `electron` (reference app development - devDependency for examples only)
- `electron-builder` (packaging for Electron reference app)

*Review Adjustment (2026-01-16): Added Playwright and Electron dependencies per GPT review findings.*

## Tooling and CI/CD
- GitHub Actions: Node 22.x build matrix
- Package publishing: npm with `NPM_TOKEN` secret
- Documentation build: typedoc + static site publishing (optional)

## External Services
- LLM providers are accessed indirectly through the CLI (Anthropic, OpenAI, Google).
- SDK does not make direct provider API calls.

## Security Considerations
- No runtime dependency supply-chain risk for MVP (core Node only).
- If optional dependencies are used, pin versions and use lockfiles.
- Dependabot or equivalent for dev dependency updates.
