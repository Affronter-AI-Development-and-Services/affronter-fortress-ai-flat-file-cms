# 🛡️ Application Hardening & OWASP Protections

Detailed implementation specifications for eliminating top application vulnerability classes:

---

## 1. Cross-Site Scripting (XSS)
- **Output Sanitization:** Context-aware encoding functions (`htmlspecialchars($val, ENT_QUOTES | ENT_HTML5, 'UTF-8')`).
- **Markdown Rendering:** Raw HTML tags inside Markdown content are stripped or sanitized through a strict whitelist.
- **Content Security Policy (CSP):** Enforces `default-src 'self'` and disallows `unsafe-inline` scripts.

---

## 2. Cross-Site Request Forgery (CSRF)
- **Synchronizer Token Pattern:** State-changing HTTP requests (`POST`, `PUT`, `DELETE`) require a cryptographically verified token.
- **Origin Validation:** Headers `Origin` and `Referer` are strictly compared against the site's canonical domain.

---

## 3. Path Traversal & File Inclusion
- **Allowlisted Roots:** File operations are strictly locked to designated subdirectories:
  ```php
  $realPath = realpath($targetPath);
  if ($realPath === false || !str_starts_with($realPath, realpath(CONTENT_ROOT))) {
      throw new SecurityException("Path traversal attempt blocked.");
  }
  ```
- **Zero Dynamic Includes:** `include` or `require` of user-controlled variables is strictly prohibited.
