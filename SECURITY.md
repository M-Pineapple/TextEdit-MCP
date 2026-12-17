# Security

TextEdit MCP runs locally over stdio and creates new `.rtf` files using native formatting APIs.

## File-path boundaries

- Document creation is restricted to new `.rtf` files inside the current user's home directory.
- Hidden directories, overwrites of existing files, and traversal paths escaping `$HOME` are refused.
- Diagnostics are written to `stderr` only so the `stdout` MCP wire stays clean.

## Reporting a vulnerability

Use GitHub's private advisory form:

https://github.com/M-Pineapple/TextEdit-MCP/security/advisories/new

Do not open a public issue for a vulnerability.
