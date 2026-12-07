# 📜 Operational Security & Secret Hygiene

Operational procedures ensuring the integrity of production deployments:

---

## Secret Management
- **Environment Isolation:** Configuration secrets, API tokens, and private keys reside exclusively in server environment variables or uncommitted `.env` files.
- **Zero Secrets in Git:** Continuous automated scans (GitHub Secret Scanning) prevent accidental commits of keys.
- **Safe Example Values:** Documentation strictly utilizes sanitized placeholders (`YOUR_API_TOKEN_HERE`).

---

## Error Handling & Debugging
- **Fail Closed:** When an unhandled exception occurs, the system logs technical details internally and renders a generic error template.
- **No Stack Traces in Production:** `display_errors` is forced to `Off` in all production execution paths.
- **Information Leakage Prevention:** Server banners, PHP version tags, and detailed software version headers are suppressed.
