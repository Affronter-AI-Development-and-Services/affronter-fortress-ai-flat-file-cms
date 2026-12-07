# plugin-development.md

# Plugin Development Guide

**Status:** Draft SDK requirements; no stable plugin API is asserted.

## Design goals

- Versioned plugin manifests and compatibility declarations.
- Explicit permissions and optional capabilities.
- Documented lifecycle hooks and uninstall behavior.
- Isolated configuration and storage.
- Secure update and dependency management.
- Unit, integration and accessibility tests.

## Proposed lifecycle

`discover -> validate manifest -> verify compatibility -> authorize -> install -> activate -> monitor -> update/rollback -> uninstall`

## Required plugin documentation

Every plugin should provide a README, license, version, supported CMS versions, dependency list, permission explanation, configuration reference, test instructions and security contact.

## Review checklist

- [ ] Validate inputs and escape output.
- [ ] Check capabilities and CSRF protection for state changes.
- [ ] Avoid raw SQL assumptions and unsafe file writes.
- [ ] Avoid bundled credentials and telemetry without consent.
- [ ] Verify upgrade and uninstall paths.
- [ ] Document data processing and privacy impacts.

## Commercial ecosystem

The open-source Fortress core and separate WordPress commercial plugin ideas must be kept distinct. **Intelligence Map** (linguistic statistics from published content) and an **AI-based CookieBar** are potential independent products, not asserted Fortress modules.
