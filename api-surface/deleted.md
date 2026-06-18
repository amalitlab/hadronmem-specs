---
name: TODOs / unknowns (api-surface)
id: 019e617b8ee079cb94d26629186019fb
description: "Open items in api-surface: h-set-active-memory server-side reader doesn't exist (spec 022 D4a hint signal only). Deprecated addAgentToApp/removeAgentFromApp mutations remain wired pending portal-caller migration."
tags:
  - spec
  - p3
data:
  version: 0.0.1
nodes:
  - id: 019e617b8dbb791cad0efc0b39864e87
    loc: cor:api
    rel: "p3: TODOs and unknowns in api-surface"
  - id: 019e617b8e777d36878628fb11b9b20c
    loc: cor:api:020:01
    rel: "p1: TODO about h-set-active-memory's missing server-side reader references this tool list"
---

## TODOs / unknowns

- `h-set-active-memory` — server-side reader for `activeMemoryUrn` does not exist; doc tracks the spec-022 D4a hint-signal intent. Server.ts has a `TODO(spec-022-cleanup)` referencing Q-2026-05-07-001.
- The deprecated `addAgentToApp` / `removeAgentFromApp` mutations remain wired; removal is gated by portal-caller migration.

