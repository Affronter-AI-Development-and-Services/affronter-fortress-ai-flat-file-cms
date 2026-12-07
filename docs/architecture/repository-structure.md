# 📂 Repository & Project Structure

The project follows a modular, standardized directory layout optimized for clean separation of concerns and automated deployment pipelines:

```text
affronter-fortress-ai-flat-file-cms/
├── .github/                  # GitHub workflows, instructions, and configurations
│   ├── instructions/         # Domain-specific Copilot instructions
│   ├── workflows/            # CI/CD security audits, linting, and automated testing
│   └── copilot-instructions.md # Repository-level rules and engineering laws
│
├── app/                      # Application Core Logic
│   ├── Controllers/          # Request handlers for Web, API, and Admin
│   ├── Middleware/           # Security, authentication, and session filters
│   ├── Models/               # Content representations and metadata objects
│   ├── Services/             # Search, indexing, markdown parsing, and caching
│   └── Support/              # Utility helpers, path sanitizers, and crypto wrappers
│
├── config/                   # System & Security Configuration (Zero-Trust)
│   ├── app.php               # General platform settings
│   ├── security.php          # CSP directives, session lifetimes, and rate limits
│   └── mcp.php               # AI agent permissions and MCP endpoints
│
├── content/                  # Flat-File Content Store
│   ├── pages/                # Root pages (Home, About, Contact, Services)
│   ├── posts/                # Chronological articles and news
│   ├── docs/                 # Structured technical documentation
│   └── shared/               # Reusable snippets, headers, and navigation models
│
├── public/                   # Public Web Root (Exposed to HTTP Server)
│   ├── assets/               # Compiled CSS, JavaScript, fonts, and icons
│   ├── media/                # Uploaded images and documents (isolated execution)
│   ├── index.php             # Single entry point
│   ├── .htaccess             # Apache rewrite rules and security restrictions
│   └── robots.txt            # Search engine directives
│
├── storage/                  # Protected Runtime Storage (Outside Public Root)
│   ├── cache/                # Compiled PHP array indexes and rendered fragments
│   ├── logs/                 # Security audit logs and operational error traces
│   └── sessions/             # Encrypted session files
│
├── themes/                   # Template Engine & Skins
│   └── default/              # Accessible, responsive default theme
│
├── plugins/                  # Modular Plugin & Connector Framework
│   ├── mcp-server/           # Model Context Protocol integration
│   └── search-indexer/       # In-memory inverted index for fast full-text search
│
├── tests/                    # Automated Test Suite
│   ├── Unit/                 # Isolated unit tests for core services
│   ├── Integration/          # End-to-end request and routing validation
│   └── Security/             # OWASP vulnerability probes and path traversal tests
│
├── docs/                     # Technical Documentation Suite (Markdown)
├── composer.json             # PHP Dependency Manifest (PHP >= 8.2)
├── LICENSE                   # MIT License
└── README.md                 # Project Overview & Mars Command Center
```
