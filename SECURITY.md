# Security Policy

## Reporting a vulnerability

Do not open a public GitHub issue for an undisclosed security vulnerability.

Use GitHub's private vulnerability reporting on [`anwerj/gia-db`](https://github.com/anwerj/gia-db/security/advisories/new) if enabled, or contact the repository maintainer directly before disclosing details publicly.

Include the affected component (`db/`, `go/`, or `mcp/`), version or commit SHA, reproduction steps, and impact.

## Token and transport guidance

- Use a fine-grained GitHub personal access token scoped only to the single repository acting as the database, with **Issues: Read and write** and **Metadata: Read-only**.
- Store tokens outside the repository. Never commit tokens to issues, comments, fixtures, or configuration files.
- `gia-mcp http` binds to loopback (`127.0.0.1:8080`) by default and does not add its own HTTP authentication layer. Only pass `--allow-non-loopback` when network exposure of the MCP endpoint and its configured GitHub token is intentional and protected by your network boundary.
