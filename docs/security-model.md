# security-model.md

# Security Model and Release Gates

**Status:** Security requirements, not a certification or completed audit.

## Baseline

- Zero Trust and least privilege.
- Deny by default; explicit permissions for users, plugins and agents.
- Input validation, output encoding and safe path resolution.
- CSRF protection, session security and strong authentication for admin actions.
- Rate limiting and abuse monitoring for exposed endpoints.
- Secrets in environment or dedicated secret stores, never in Git.
- Dependency pinning, vulnerability monitoring and software bill of materials where practical.
- Structured, privacy-aware audit logs and retention limits.

## Flat-file-specific controls

1. Reject `../`, symlink escapes and unsafe canonical paths.
2. Separate writable content from executable code where possible.
3. Use atomic file replacement, locking and integrity checks.
4. Validate YAML/JSON against strict schemas and resource limits.
5. Sanitize or safely render untrusted Markdown and uploads.
6. Enforce authorization per file, operation and tenant/site scope.
7. Back up before migrations and test restoration regularly.

## MCP and AI safety

- Read-only default for agent tools.
- Separate read, content-edit and admin scopes.
- Require explicit human approval for destructive or security-sensitive actions.
- Treat retrieved documents and tool responses as untrusted input.
- Record tool name, actor, timestamp, target and outcome without logging secrets.
- Defend against prompt injection and overbroad connector permissions.

## Release gate

**NO-GO** if critical vulnerabilities, leaked credentials, missing rollback, unreviewed permission changes or failed core tests remain. Record findings, remediation, regression tests and approver before release.

## Disclosure

Create a root `SECURITY.md` with supported versions and a private vulnerability reporting channel before accepting public security reports.
