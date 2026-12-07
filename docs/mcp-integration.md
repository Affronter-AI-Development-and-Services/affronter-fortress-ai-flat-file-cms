# mcp-integration.md

# Model Context Protocol Integration

**Status:** Integration design proposal; no Fortress MCP endpoints are claimed as implemented.

## Objective

Enable authorized AI agents to discover and execute narrowly scoped CMS operations through an MCP-compatible interface.

## Proposed tool classes

| Scope | Example operations | Approval |
|---|---|---|
| Read | List posts, inspect metadata, retrieve media descriptions | Standard access controls |
| Content edit | Propose ALT text, update drafts, edit metadata | Scoped editor permission and change log |
| Administrative | Manage plugins, users, policies or publication settings | Explicit elevated authorization and human approval |

## Required safeguards

- Authenticated identities and per-tool authorization.
- Strict input schemas and output limits.
- Read-only default and least-privilege tokens.
- No exposure of filesystem paths, secrets or private drafts to unauthorized agents.
- Protection against prompt injection in CMS content.
- Audit logs, idempotency and rollback for mutations.
- Rate limits, quotas and clear error handling.

## Integration test plan

1. Discover available tools using a test identity.
2. Verify denied access for unauthorized operations.
3. Test safe metadata edits in staging.
4. Validate logs and rollback.
5. Confirm agent cannot escalate from editor to administrator.

## Related observation

The team has reported successful Gemini-assisted WordPress media metadata editing on cms-blogger.eu. That experience is **not** evidence that Fortress implements the same integration.
