# Protocol model, host boundary and conformance

Status: implemented

Source inventory observed at `e64b234f7cd4b47af1b60f825a2c5d99794ce40b`. This status describes existing source boundaries, not a new design approval, claim of correctness or qualification.

Protocol definitions bound request/response and transport behavior. Host effects remain outside the pure model; independent conformance is required for protocol assurances. The imported server has its own admission gate.

| Boundary | Existing owning source |
| --- | --- |
| Model source and export surfaces | [src](../../src), [crates](../../crates), [language](../../language) |
| Transport and wire behavior | [TRANSPORT.md](../../TRANSPORT.md), [JSON-CODEC.md](../../JSON-CODEC.md) |
| Tools, resources, tasks and lifecycle | [TOOLS.md](../../TOOLS.md), [RESOURCES.md](../../RESOURCES.md), [TASKS.md](../../TASKS.md), [LIFECYCLE.md](../../LIFECYCLE.md) |
| Provider effects and acceptance | [PROVIDER-EFFECTS.md](../../PROVIDER-EFFECTS.md), [CONFORMANCE.md](../../CONFORMANCE.md), [CI.md](../../CI.md) |
| Pinned admission tools | [Justfile](../../Justfile), [prismpm.lock](../../prismpm.lock), [lexlean.lock](../../lexlean.lock) |
| Imported server boundary | [lexlean-mcp/ARCHITECTURE_INDEX.md](../../lexlean-mcp/ARCHITECTURE_INDEX.md) |

Follow the existing [verification map](../../VERIFICATION.md) and [repository governance](../../GOVERNANCE.md). Record exact-revision tests separately; this page does not change product gates.
