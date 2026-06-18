---
name: cor:dmo — Data Model
id: 019e61808a5c7ea8b7072a1754650517
description: "Root: entities, relationships, addressing (URNs), cross-cutting invariants. Authoritative source is hadron-server/prisma/schema.prisma; this doc is the navigation map, the schema is the contract."
abstract: The persistent shape of Hadron — entities, relationships, addressing, and the cross-cutting invariants that don't fall out of column types. The authoritative source is prisma/schema.prisma; this corpus is the navigation map. Covers the audit five-tuple, multi-tenancy/scoping, soft-delete, the Node model's special fields, App-membership primitives, and a citable rule per Prisma entity.
abstractOriginHash: eda79b37
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: the persistent shape of Hadron — entities, relationships, addressing, cross-cutting invariants"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:dmo — Data Model

The persistent shape of Hadron: the entities, how they relate, how they are addressed (URNs in `cor:urn`), and the cross-cutting invariants that don't fall out of the column types.

**Authoritative source: `hadron-server/prisma/schema.prisma`.** This corpus is the navigation map; the schema is the contract.

## Features
- **010 Common shape & invariants** — the audit five-tuple, multi-tenancy, the tenancy/scoping pivots, soft-delete.
- **020 Node model** — `seq` ordering, the `abstract` column (spec 031), abstract staleness (spec 032).
- **030 App membership** — the spec-023 membership & sharing primitives.
- **Entities** — one citable rule per Prisma model, under `cor:dmo:040`+.

Companion modules: `cor:api` (what callers invoke against these entities), `cor:acl` / `cor:aut` (who can see and write what), `cor:cht` (how chats are organized on top of nodes).

