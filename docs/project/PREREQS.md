# Prerequisites: limerIQ Embedded SDK

**Version**: 1.0.0 | **Last Updated**: 2026-01-16

## Required Services

| Service | Purpose | Status | Setup Notes |
|---------|---------|--------|-------------|
| limerIQ CLI | Core execution engine | **Ready** | Must be installed globally or at explicit path |
| Node.js 22.5+ | Runtime environment | **Ready** | Required for built-in SQLite support |
| npm registry | Package publishing | **Ready** | Standard npm publish workflow |

## Required Secrets

| Secret Name | Purpose | Required For |
|-------------|---------|--------------|
| `NPM_TOKEN` | npm package publishing | CI/CD publishing only |
| `GITHUB_TOKEN` | GitHub Actions CI | CI/CD workflows only |

**Note**: No secrets required for local development or testing.

## Local Development Prerequisites

### Core Requirements

| Requirement | Version | Verification |
|-------------|---------|--------------|
| Node.js | 22.5+ | `node --version` |
| npm | 10+ | `npm --version` |
| limerIQ CLI | Latest | `limeriq --version` |
| Git | 2.30+ | `git --version` |

### Database/Storage

| Component | Requirement | Notes |
|-----------|-------------|-------|
| SQLite | Built-in to Node 22.5+ | No external installation needed |
| File system | Standard | Session files stored in `~/.limeriq/sessions/` |

### Docker

**Not required** for SDK development. The SDK wraps the CLI binary directly.

### Migrations

**Not applicable** for MVP. In-memory session storage only.

Post-MVP persistent sessions may require migration scripts.

## Verification Steps

Run these commands to verify your development environment:

```bash
# 1. Check Node.js version (must be 22.5+)
node --version
# Expected: v22.5.0 or higher

# 2. Check npm version
npm --version
# Expected: 10.x or higher

# 3. Check limerIQ CLI installation
limeriq --version
# Expected: semver version string

# 4. Check CLI stdio mode works
echo '{"type":"ping"}' | limeriq --stdio --help 2>&1 | head -5
# Should show CLI help or protocol response

# 5. Verify Node.js SQLite support (optional)
node -e "require('node:sqlite'); console.log('SQLite OK')"
# Expected: SQLite OK

# 6. Verify project builds
npm run build:install
# Expected: Build completes without errors
```

### Quick Verification Script

```bash
#!/bin/bash
# Run: bash scripts/verify-prereqs.sh

echo "=== limerIQ SDK Prerequisites Check ==="

# Node.js
NODE_VERSION=$(node --version 2>/dev/null | sed 's/v//')
if [[ -z "$NODE_VERSION" ]]; then
  echo "FAIL: Node.js not installed"
  exit 1
elif [[ "$(printf '%s\n' "22.5.0" "$NODE_VERSION" | sort -V | head -n1)" != "22.5.0" ]]; then
  echo "FAIL: Node.js $NODE_VERSION < 22.5.0 required"
  exit 1
else
  echo "PASS: Node.js $NODE_VERSION"
fi

# limerIQ CLI
if command -v limeriq &> /dev/null; then
  echo "PASS: limerIQ CLI installed at $(which limeriq)"
else
  echo "FAIL: limerIQ CLI not found in PATH"
  exit 1
fi

# npm
if command -v npm &> /dev/null; then
  echo "PASS: npm $(npm --version)"
else
  echo "FAIL: npm not found"
  exit 1
fi

echo "=== All prerequisites verified ==="
```

## Open Blockers

| Blocker | Severity | Status | Resolution |
|---------|----------|--------|------------|
| None | - | - | All prerequisites ready |

## Environment Variables

### Required for Development

None required for local development.

### Required for CI/CD

| Variable | Purpose | Where Set |
|----------|---------|-----------|
| `NPM_TOKEN` | Package publishing | GitHub Secrets |
| `LIMERIQ_CLI_PATH` | CLI binary for tests | CI workflow |
| `LIMERIQ_TEST_TIMEOUT` | Test timeout override | CI workflow |

### Optional

| Variable | Purpose | Default |
|----------|---------|---------|
| `LIMERIQ_DEBUG` | Enable debug logging | `false` |
| `LIMERIQ_HEADLESS_APPROVALS` | Headless approval policy | `false` |

## Platform Support

| Platform | Status | Notes |
|----------|--------|-------|
| macOS (ARM64) | **Supported** | Primary development platform |
| macOS (x64) | **Supported** | CI tested |
| Linux (x64) | **Supported** | CI tested |
| Windows (x64) | **Untested** | Planned for post-MVP |

## Summary

**Prereq Readiness**: All prerequisites are **Ready** for development.

| Category | Status |
|----------|--------|
| Runtime (Node.js) | Ready |
| CLI (limerIQ) | Ready |
| Build tools (npm) | Ready |
| Secrets | Ready (CI only) |
| Database | Ready (built-in SQLite) |
| Platform support | Ready (macOS/Linux) |

---

## Revision History

| Date | Version | Author | Changes |
|------|---------|--------|---------|
| 2026-01-16 | 1.0.0 | Pre-Handoff Audit | Initial creation |
