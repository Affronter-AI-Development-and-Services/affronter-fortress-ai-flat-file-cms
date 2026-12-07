# installation.md

# Installation Guide (Preparation Draft)

**Status:** Not executable yet. Commands, package names and requirements must be derived from the audited repository.

## Before installation

- Confirm supported PHP version and required extensions from actual code.
- Confirm web server and operating system compatibility.
- Obtain a reviewed release archive or tagged Git revision.
- Prepare a non-production staging environment and backups.
- Verify file ownership, write permissions and secret management.

## Intended installation workflow

1. Clone or download a verified release.
2. Review release notes and checksums where available.
3. Install pinned dependencies using the project's documented package manager.
4. Copy an example configuration, never production secrets.
5. Configure content and cache directories outside publicly executable paths where feasible.
6. Apply minimum permissions and HTTPS settings.
7. Run validation, tests and health checks.
8. Create a test content item and verify safe rendering.
9. Record version and rollback procedure.

## Missing verified information

- [ ] Actual repository URL and release tag.
- [ ] Dependency installation command.
- [ ] Required environment variables.
- [ ] Web server routing rules.
- [ ] Installer or bootstrap command.
- [ ] Automated test command.

**Do not publish invented shell commands as official installation instructions.**
