# Security & Data Integrity Policy

## Reporting Security Vulnerabilities or Provenance Errors

We treat both **software security bugs** and **factual/provenance errors in published evidence tables** with equal urgency.

- **Security issues** (e.g., unsafe deserialization, path traversal in MCP server, supply-chain issues): Please email `automorphic.ops@gmail.com` before opening a public issue.
- **Data provenance or identity-mapping errors** (e.g., an incorrect SEC Accession citation, false-positive on a legitimate rename, or missed ticker reuse case): Please open a GitHub Issue with the exact SEC Accession number or primary-source link so the correction is auditable in public history.

## Scope Guarantees & Honest Boundaries
- Our MCP server (`automorphic-pit mcp`) is strictly **read-only**, uses Python stdlib JSON-RPC 2.0 over stdio, makes no outbound network calls itself, and redacts raw payload values from violation findings.
- **Client/Host Boundary**: Like any local MCP server, tool outputs (structured audit JSON) are returned to the connected AI client/host, which may forward them to a remote LLM. Validate workflows on public or synthetic fixtures before connecting an external LLM host to proprietary local tables.
