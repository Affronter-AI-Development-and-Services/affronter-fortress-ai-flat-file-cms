---
applyTo: "**/*.{php,phtml,inc}"
---

# PHP team rules

- Declare strict types in new PHP files: `declare(strict_types=1);`
- Confine file reads and writes to a configured content, media, or cache root after `realpath` checks.
- Never build an include path, shell command, or header from raw user input.
- Escape on output with the matching function (`htmlspecialchars` with `ENT_QUOTES` and UTF-8, or a project helper). Do not concatenate untrusted HTML.
- Authentication and permission checks happen on the server before the action. Hide the control in the template as well, but the template is not the control.
- Store passwords only with `password_hash`. Compare with `password_verify`.
- Session cookies: `HttpOnly`, `Secure`, `SameSite=Lax` or stricter. Regenerate the session ID after login.
- Return generic errors to the browser. Put diagnostic detail in a server log that excludes secrets and personal data.
- Uploads: allowlist extension and detected type, store outside the script root when possible, and never use the client filename as the storage path.
