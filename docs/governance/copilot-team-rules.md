# 🤝 Copilot Team Rules & Engineering Laws

These rules apply to every Copilot suggestion, pull request, human contribution, and automated agent change in this repository.

---

## The 4 Non-Negotiable Laws

### 1. Security by Design
- New code is deny-by-default: no access, no upload, and no publishing unless explicit checks pass.
- Canonicalize all file paths before use. Reject `..`, null bytes, and root escapes.
- Use native platform primitives (`password_hash`, `random_bytes`). Do not invent custom crypto.

### 2. OWASP ASVS Compliance
- Broken access control: Every route has explicit permission checks.
- Zero injection: No `eval`, dynamic `include`, or unchecked command execution.
- Escape all output according to its rendering context.

### 3. Least Privilege
- Default roles possess minimal privileges.
- Plugins and themes are scoped strictly to their designated folders.
- GitHub Actions workflows use the minimum required token permissions (`contents: read`).

### 4. Privacy by Design
- Minimum personal data collection. No third-party trackers or telemetry by default.
- Never commit credentials, private tokens, or customer data to Git repositories or logs.
