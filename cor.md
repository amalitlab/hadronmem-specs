---
name: cor — Core platform
id: 019ecf1a1d007e2ba0fdaab3449a4d9c
abstract: "The Hadron core platform: the cross-cutting contracts every product surface (portal, CLI, clients, 3rd-party MCP) consumes from the server — data model, auth, access-control, URN grammar, agents, apps, chats, specs, integrations, RAG, and the API surface. Product-rooted corpus; surface-specific law lives under its own product (por, cli)."
abstractOriginHash: 7a5fcc38
tags:
  - spec
  - p0
data:
  version: 0.0.1
---

# cor — Core platform

Cross-cutting platform contracts, owned by the server and consumed by every surface.

## Modules
- **aut** auth · **acl** access-control · **dmo** data-model · **urn** urn-scheme
- **agt** agents · **app** apps · **cht** chats · **spc** specs
- **int** integrations · **rag** vector/RAG · **api** api-surface

Surface-specific contracts live under their own product root (`por`, `cli`).
