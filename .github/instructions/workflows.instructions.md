---
applyTo: "**/.github/workflows/**/*.{yml,yaml}"
---

# Workflow team rules

- Set an explicit `permissions` block. Use `contents: read` unless a later step must write.
- Do not grant `secrets: write`, `actions: write`, or `security-events: write` unless that job uploads a finding or rotates a secret.
- Pin third-party actions to a commit SHA. Do not introduce a tag that floats, and never use `@main` for a new action.
- Do not check out a pull request head with `pull_request_target` and then run its scripts.
- Workflows must not print secrets, tokens, or environment dumps.
