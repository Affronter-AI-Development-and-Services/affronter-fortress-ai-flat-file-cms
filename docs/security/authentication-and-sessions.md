# 🔑 Authentication & Session Security

Affronter Fortress AI Flat File CMS implements industry-standard cryptographic algorithms for identity management.

---

## Credential Security
- **Password Hashing:** Native `password_hash()` utilizing **Argon2id** (`PASSWORD_ARGON2ID`) with high memory and time cost parameters.
- **Zero Plaintext Storage:** Passwords and API tokens are never written to disk in plain text.
- **Brute-Force Protection:** Exponential backoff and IP-level throttling after 5 consecutive failed authentication attempts.

---

## Session Hygiene
- **Session Tokens:** Cryptographically random 256-bit identifiers generated via `random_bytes()`.
- **Cookie Flags:** Mandatory enforcement of:
  - `Secure`: Transmitted solely over HTTPS.
  - `HttpOnly`: Inaccessible to client-side JavaScript (mitigating XSS token theft).
  - `SameSite=Strict`: Protects against Cross-Site Request Forgery (CSRF).
- **Session Expiration:** Absolute expiration after 8 hours; inactivity timeout after 30 minutes.
- **Regeneration:** Session identifiers are regenerated on every privilege escalation or login action.
