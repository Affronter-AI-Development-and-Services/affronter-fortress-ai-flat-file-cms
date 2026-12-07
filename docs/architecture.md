# architecture.md

# Affronter Fortress AI Flat File CMS: Architecture

**Status:** Proposed architecture; not yet validated against the source tree.

## Purpose

Design a modular content management system that can store content as versionable files, expose controlled extension interfaces and integrate AI-assisted workflows without making an external database mandatory for the core.

## Conceptual layers

1. **HTTP/application layer:** routing, request validation, authorization, response rendering.
2. **Content layer:** Markdown documents and structured YAML/JSON metadata, subject to schema validation.
3. **Storage layer:** canonical path handling, atomic writes, locking, backups and version history.
4. **Presentation layer:** themes, templates, escaping and accessible UI components.
5. **Extension layer:** plugins and connectors with documented lifecycle hooks.
6. **AI integration layer:** optional MCP adapters with scoped, auditable operations.
7. **Operations layer:** logging, health checks, testing, deployment and rollback.

## Proposed content lifecycle

`Request -> authentication/authorization -> validate -> resolve safe path -> read or stage write -> render or commit -> audit log`

## Architectural decisions to verify

- PHP runtime and minimum supported version (PHP 8.2+ is a proposal, not a verified requirement).
- File formats, front matter conventions and metadata schemas.
- URL routing and multilingual slug rules.
- Concurrent writes, locking, cache invalidation and search indexing.
- Plugin isolation, API versioning and update compatibility.
- Backup and disaster recovery under high content volume.

## Non-goals and cautions

Flat-file storage does **not** eliminate XSS, path traversal, insecure deserialization, supply-chain or authorization risks. No performance guarantee should be published without reproducible benchmarks.

## Acceptance evidence required

Architecture decision records (ADRs), code map, threat model, integration tests, load tests and documented recovery exercises.
