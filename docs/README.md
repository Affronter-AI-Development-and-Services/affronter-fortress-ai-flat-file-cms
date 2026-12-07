# README.md

# Affronter Fortress AI Flat File CMS | Documentation Hub

**Status:** Draft documentation, pending source-code verification  
**Project direction:** Open source  
**Target:** A modular, AI-ready, security-conscious flat-file CMS.

This directory contains the proposed documentation for **Affronter Fortress AI Flat File CMS**. Statements here describe design intentions unless explicitly marked as verified. They are not evidence of a deployed feature.

## Documentation index

- [Architecture](architecture.md)
- [Security model](security-model.md)
- [Installation](installation.md)
- [Configuration](configuration.md)
- [MCP integration](mcp-integration.md)
- [Plugin development](plugin-development.md)
- [Connector framework](connector-framework.md)
- [Integration atlas](integration-atlas.md)
- [Marketplace vision 2040](marketplace-vision-2040.md)
- [AI agent architecture](ai-agent-architecture.md)

## Project principles

1. Open-source core with transparent governance and documentation.
2. Flat-file content storage, with Markdown, YAML and JSON considered as formats.
3. Modular extension points, subject to actual implementation and security review.
4. AI and MCP integration through explicit, scoped permissions.
5. Security and privacy by design; backups, testing and rollback before release.
6. Accessible, maintainable and internationalization-ready interfaces as design goals.

## Repository publishing rules

- Keep the main project overview in the root `README.md`.
- Place technical chapters in `docs/`.
- Never commit secrets, live credentials, production databases, personal data or unreviewed FTP exports.
- Do not claim a component is production-ready until tests and release gates are documented.
- Open-source license choice remains to be finalized and legally checked; MIT has been discussed as a candidate.

## Verification checklist

- [ ] Confirm directory layout against actual code.
- [ ] Confirm runtime versions and dependencies.
- [ ] Confirm implemented APIs, extension hooks and MCP endpoints.
- [ ] Perform security and license audit.
- [ ] Add reproducible installation and tests.

## Collaboration

These drafts are intended for review by the Affronter Copilot development team and GitHub Copilot. Propose changes through reviewed pull requests. Preserve a changelog and distinguish **planned**, **prototype**, **tested** and **released** features.
