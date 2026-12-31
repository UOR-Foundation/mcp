# Documentation and ownership register

| Area | Source |
| --- | --- |
| Protocol model and exports | [`src`](../src), [`crates`](../crates), [`language`](../language) |
| Claim model and evidence | [`model`](../model), [CONFORMANCE.md](../CONFORMANCE.md), [`features`](../features) |
| Protocol behavior | [TRANSPORT.md](../TRANSPORT.md), [TOOLS.md](../TOOLS.md), [RESOURCES.md](../RESOURCES.md), [TASKS.md](../TASKS.md), [LIFECYCLE.md](../LIFECYCLE.md) |
| Independent acceptance | [CI.md](../CI.md), [CONFORMANCE-RUN.md](../CONFORMANCE-RUN.md), [VERIFICATION.md](../VERIFICATION.md) |
| SDK and compiler pins | [`prismpm.lock`](../prismpm.lock), [`lexlean.lock`](../lexlean.lock), [`standards.lock`](../standards.lock), [Justfile](../Justfile) |
| LexLean MCP server (folded in) | [`lexlean-mcp`](../lexlean-mcp) and its [own register](../lexlean-mcp/docs/README.md) |
| Governance and authority | [GOVERNANCE.md](../GOVERNANCE.md), [AGENTS.md](../AGENTS.md), [SECURITY.md](../SECURITY.md) |

Accountable project appointments must be established by the accepted Foundation process; no new appointment is asserted.

## Repository implementation boundaries

- [Repository architecture and source boundaries](architecture/repository-boundaries.md).

## Embedded architecture registers

These are existing component entrypoints and retain their own local verification scope. They do not inherit root qualification.

- [lexlean-mcp/ARCHITECTURE_INDEX.md](../lexlean-mcp/ARCHITECTURE_INDEX.md)
