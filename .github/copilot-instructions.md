# Copilot team rules

These rules apply to every Copilot suggestion, edit, review, and cloud-agent change in this repository. Customers and contributors who keep this file receive the same rules.

Affronter Fortress AI Flat File CMS is a flat-file CMS in PHP, HTML, CSS, and JavaScript. Do not add a database, a new framework, or a new runtime unless the task explicitly asks for it.

The four laws below are mandatory. If a request conflicts with them, follow the laws and say what you refused to weaken.

## 1. Security by Design

- Secure by default. New code is deny-by-default: no access, no upload, no publish, and no admin action unless a check allows it.
- Treat every request, filename, front matter field, query value, header, and file body as untrusted.
- Validate input with allowlists. Canonicalize paths before use. Reject `..`, null bytes, absolute paths, and paths that escape the intended root.
- Encode output for the context that receives it: HTML, attribute, URL, JavaScript, CSS, or shell.
- Keep authorization next to the action it protects. Do not rely on hidden UI or client-side checks.
- Fail closed. On error, do not fall back to a broader permission, a public file, or a debug dump.
- Use platform primitives: `password_hash` / `password_verify`, `random_bytes`, and prepared handling of structured files. Do not invent crypto, session IDs, or token formats.
- Do not disable, bypass, or "temporarily" comment out a security control to make a demo or a test pass.

## 2. OWASP

Design and review against the OWASP Top 10 and the OWASP Application Security Verification Standard. For this stack, always check:

- Broken access control: every read, write, delete, and admin route has an explicit permission check.
- Injection: no command execution, dynamic `include`/`require`, `eval`, or `unserialize` of user data. No SQL if a data store is added later; use parameterized queries only.
- XSS: escape on output. Do not mark content safe unless it passed a maintained sanitizer and the task requires HTML.
- CSRF: state-changing requests need a same-origin check and a token or equivalent control.
- Security misconfiguration: no sample passwords, permissive CORS, directory listing, or `display_errors` in production paths.
- Vulnerable components: do not add a dependency when a small standard-library solution is enough. Pin new dependencies.
- Authentication failures: hash passwords, rate-limit credential attempts, and set `Secure`, `HttpOnly`, and `SameSite` on session cookies.
- Integrity: do not load remote code, skins, or plugins from an unpinned URL.
- Logging failures: log security events without secrets or personal data. Do not log passwords, tokens, session IDs, or full request bodies.
- SSRF and path traversal: resolve and confine every file and outbound URL to an allowlist.

## 3. Least privilege

- The default role can do the least that still lets the feature work.
- A plugin, theme, or module may read only its own scope and the public content root. It must not read secrets, other tenants' private content, or parent directories.
- GitHub Actions use the smallest `permissions` block. Default to `contents: read`. Add a write permission only for the job that needs it.
- Examples and docs use placeholder secrets such as `YOUR_TOKEN_HERE`, never real values.
- Do not widen a token, file permission, or role to work around an error. Fix the check or ask for a narrower design.

## 4. Privacy by Design

- Collect the minimum personal data the feature needs. Do not add analytics, fingerprinting, or extra profile fields by default.
- Do not put personal data, customer content, credentials, or private uploads in git, issues, logs, or Copilot examples.
- Privacy-friendly default: no third-party tracker unless the site owner explicitly adds one and the change includes a consent point.
- Keep personal data in one identifiable place so it can be exported or deleted. Do not copy it into caches that get committed.
- Do not put personal data in URLs, filenames, or error pages.
- Configuration secrets stay outside content files and outside the repository.

## Repository boundaries

- Stack: PHP 8.2+, HTML, CSS, and JavaScript. Flat files are the content store.
- Do not commit `.env`, keys, tokens, `vendor/`, caches, logs, or local config.
- Do not generate exploit steps, payloads, or proof-of-concept attacks. Fix and harden instead.
- Preserve existing behavior unless the task asks for a change.
- When code and these rules disagree, the rules win for new changes; do not silently rewrite unrelated code.
