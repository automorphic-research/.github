# Security & Data Integrity Policy

## Reporting Security Vulnerabilities or Provenance Errors

We treat both **software security bugs** and **factual/provenance errors in published evidence tables** with equal urgency.

- **Security issues** (e.g., unsafe deserialization, path traversal in MCP server, supply-chain issues): Please email `automorphic.ops@gmail.com` before opening a public issue.
- **Data provenance or identity-mapping errors** (e.g., an incorrect SEC Accession citation, false-positive on a legitimate rename, or missed ticker reuse case): Please open a GitHub Issue with the exact SEC Accession number or primary-source link so the correction is auditable in public history.

## Scope Guarantees
- Our MCP server (`automorphic-pit mcp`) is strictly **read-only**, operates locally without outbound telemetry, and never uploads user price/fundamental panels to external servers.
