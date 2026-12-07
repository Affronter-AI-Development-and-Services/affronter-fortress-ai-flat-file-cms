# ⚙️ Core Architectural Principles

The design of **Affronter Fortress AI Flat File CMS** is anchored in four foundational engineering pillars:

---

## 1. File-Centric Minimalism
- **Human-Readable Formats:** All content is authored and stored in standardized Markdown (`.md`) with YAML frontmatter.
- **Zero Proprietary Locks:** Content is never trapped inside binary database dumps. It can be edited with any standard text editor, versioned via Git, and manipulated with standard CLI tools (`grep`, `sed`, `awk`).
- **No Background Daemons:** The CMS requires no running database processes (MySQL, PostgreSQL, MongoDB), reducing server memory footprint and configuration complexity.

---

## 2. Security by Default (Deny-All)
- **Zero-Trust Access Control:** Permissions are verified at every layer. By default, access is denied until an authenticated identity with appropriate roles is confirmed.
- **Input Allowlisting:** Strict validation and canonicalization of file paths, eliminating path traversal attacks (`../`, null bytes, symlink escapes).
- **Context-Aware Output Encoding:** Every rendered string is strictly sanitized and escaped for its target context (HTML, attribute, JavaScript, JSON, CSS).

---

## 3. High-Performance Determinism
- **Memory-Mapped Indexes:** Content catalogs, taxonomy trees, and tag indexes are compiled into cached PHP array maps (`opcache` accelerated).
- **Stateless Application Core:** Core runtime files remain strictly stateless, allowing horizontal scaling across container clusters with shared read-only storage.
- **Aggressive Edge Caching:** Static assets and pre-rendered HTML fragments are optimized for edge delivery via CDNs and reverse proxies.

---

## 4. AI-Native Interoperability
- **MCP Server Compatibility:** Native support for the Model Context Protocol allows AI agents to inspect, query, and draft content through secure tool interfaces.
- **Semantic Chunking:** Document structures are designed to be split into clean semantic chunks suitable for vector embeddings and retrieval-augmented generation (RAG).
- **Automated Verification Gates:** AI-generated contributions must pass strict static analysis, linting, and security audits before publication.
