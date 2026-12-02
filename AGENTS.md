# Agent rules

Follow [.github/copilot-instructions.md](.github/copilot-instructions.md) on every change.

Non-negotiable laws for this CMS:

1. Security by Design — deny by default, validate input, encode output, fail closed.
2. OWASP — access control, injection, XSS, CSRF, misconfiguration, and unsafe dependencies are in scope for every change.
3. Least privilege — smallest role, smallest workflow permission, smallest file root.
4. Privacy by Design — minimum personal data, none of it in git, logs, or examples.

Do not add exploit payloads. Harden instead. Do not commit secrets or customer content.
