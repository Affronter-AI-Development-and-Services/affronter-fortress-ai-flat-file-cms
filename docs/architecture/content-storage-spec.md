# 📝 Content Storage Specification

All content entries within Affronter Fortress AI Flat File CMS adhere to a strict Frontmatter YAML + Markdown structure.

---

## Content File Anatomy
```markdown
---
title: "Understanding Planetary Delay-Tolerant Networks"
slug: "planetary-delay-tolerant-networks"
status: "published"
date: "2026-12-05T12:00:00Z"
modified: "2026-12-07T16:00:00Z"
author:
  name: "Affronter Engineering Team"
  id: "team-core"
category: "Ecosystem Mars"
tags:
  - "DTN"
  - "Autonomous Systems"
  - "Security"
visibility: "public"
meta:
  description: "Technical architectural breakdown of delay-tolerant networking for interplanetary operations."
  robots: "index, follow"
security:
  classification: "unclassified"
  checksum: "sha256-a1b2c3d4..."
---

# Understanding Planetary Delay-Tolerant Networks

Content body authored in standard GitHub Flavored Markdown begins here...
```

---

## Frontmatter Validation Schema
- **`title`**: String, required, 1–255 characters, strictly escaped.
- **`slug`**: String, required, lowercase alphanumeric + dashes only (`^[a-z0-9-]+$`).
- **`status`**: Enum: `draft`, `review`, `published`, `archived`.
- **`visibility`**: Enum: `public`, `internal`, `restricted`.
- **`security.classification`**: Strict boundary tag controlling which roles and AI agents may index or retrieve the content.
