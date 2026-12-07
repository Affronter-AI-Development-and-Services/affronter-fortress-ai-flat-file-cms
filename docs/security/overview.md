# 🛡️ Security Overview & Threat Model

Security is not an add-on feature in Affronter Fortress AI Flat File CMS—it is the foundational constraint under which all code is authored.

---

## The Four Non-Negotiable Laws
1. **Security by Design:** Deny by default. Every action, route, and file read requires explicit authorization. Fail closed on all errors.
2. **OWASP ASVS Compliance:** Comprehensive protection against injection, access control failure, XSS, CSRF, and dependency risks.
3. **Least Privilege:** Smallest necessary role for users, plugins, and CI/CD runners. No global write permissions.
4. **Privacy by Design:** Zero personal data collected by default. No hidden trackers, zero third-party telemetry, no secrets in logs.

---

## Threat Model & Countermeasures
- **Threat:** Path Traversal (`../../etc/passwd`).  
  **Countermeasure:** Strict path canonicalization (`realpath`) verified against an allowlisted root directory.
- **Threat:** Malicious File Uploads (`shell.php`).  
  **Countermeasure:** Upload directory is outside web root or served with execution disabled (`php_flag engine off`, strict MIME inspection).
- **Threat:** Stored XSS via Markdown.  
  **Countermeasure:** High-performance HTML purifier and strict sanitization of all Markdown-generated tags.
- **Threat:** AI Prompt Injection / Tool Exploitation.  
  **Countermeasure:** Scoped MCP read/write boundaries with mandatory human-in-the-loop review gates.
