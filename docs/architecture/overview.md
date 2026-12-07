# 🏗 Architecture Overview

The Affronter Fortress AI Flat File CMS separates content storage, business logic, presentation, and security boundaries into distinct, decoupled subsystems.

```text
┌────────────────────────────────────────────────────────────────────────┐
│                        HTTP / API / MCP Request                         │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│             Security Gateway & Path Canonicalization                   │
│   (Deny-by-default, Input Validation, Rate Limiting, CSRF Shield)      │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│                      Router & Middleware Stack                         │
│       (Role-Based Access Control, Session Auth, Tenant Scoping)        │
└────────────────────────────────────┬───────────────────────────────────┘
                                     │
                                     ▼
┌────────────────────────────────────────────────────────────────────────┐
│                         Core Application Engine                        │
│    ┌──────────────────────┬─────────────────────┬──────────────────┐   │
│    │  Content Repository  │  Markdown Renderer  │  Plugin Pipeline │   │
│    └──────────┬───────────┴──────────┬──────────┴──────────┬───────┘   │
└───────────────┼──────────────────────┼─────────────────────┼───────────┘
                │                      │                     │
                ▼                      ▼                     ▼
┌─────────────────────────┐  ┌────────────────────┐  ┌───────────────────┐
│     content/ Storage    │  │    Theme Engine    │  │ MCP Tool Server   │
│ (Markdown + Frontmatter)│  │ (Clean HTML Output)│  │ (AI Agent Swarms) │
└─────────────────────────┘  └────────────────────┘  └───────────────────┘
```

---

## Key Subsystems
1. **Security Gateway:** Canonicalizes requested URI paths, verifies HTTP headers, checks CSRF tokens on mutating requests, and blocks unauthorized traversals.
2. **Router & Controller Dispatch:** Matches requests to controllers or virtual content routes without dynamic code execution (`eval` or dynamic `include`).
3. **Flat-File Content Store:** Manages reading, writing, and indexing of Markdown files located in `/content`. Implements safe file-locking (`flock`) for atomic updates.
4. **Theme & Presentation Layer:** Translates parsed content structures into semantic HTML5 with strict escaping.
5. **AI & MCP Gateway:** Bridges external autonomous agents into internal search, content retrieval, and drafting workflows with strict permission boundaries.
