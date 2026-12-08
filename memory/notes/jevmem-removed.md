---
name: jevmem-removed
description: jevmem is fully removed from the project; memory-1 and docs-1 replace it
type: decision
date: 2026-11-26
status: current
supersedes:
superseded_by:
source:
---

jevmem is fully removed: its hooks, MCP server entries, tool references and skills are gone (commit 48d1633). The memory-1 and docs-1 migration stands ([memory-layout-memory-1](memory-layout-memory-1.md), [docs-layout-docs-1](docs-layout-docs-1.md)).

**How to apply:** do not reintroduce jevmem hooks, MCP entries or skills; project memory is `memory/` only.
