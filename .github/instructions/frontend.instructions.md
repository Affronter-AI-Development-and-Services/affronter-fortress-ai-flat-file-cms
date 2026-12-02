---
applyTo: "**/*.{html,htm,css,js,mjs}"
---

# Frontend team rules

- Do not use `innerHTML`, `document.write`, or `eval` with data that can come from content, query strings, or an API.
- Encode text before inserting it into the DOM. Treat CMS content as untrusted even when an editor wrote it.
- Forms that change state use POST and include the CSRF field the server expects.
- Do not put tokens, emails, or other personal data in query strings, `localStorage`, or comments.
- Do not add third-party scripts, fonts, or trackers unless the task explicitly asks for that asset and names the host.
- Keep CSS and script changes accessible: keyboard use, visible focus, and labels on controls.
