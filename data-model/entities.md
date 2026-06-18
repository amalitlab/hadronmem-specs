---
name: Entities (catalog)
id: 019e626f394b7abf9ff9f57cd9d72ecf
description: Container for individual entity specs — one node per Prisma model (User, Organization, Memory, Node, Edge, Agent, App, AppMember, AgentSubscription, MemoryShare, MemoryMember, Session, UsageEvent, etc.) plus open-items and cascade-summary.
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019e61808a5c7ea8b7072a1754650517
    loc: cor:dmo
    rel: "p0: entity catalog — one node per Prisma model"
---

# Entities

One child node per Prisma model. The entity nodes catalog what's in
`hadron-server/prisma/schema.prisma` — they're navigation, not the
contract. The schema is.

Includes two non-entity siblings:

- **todo** — notable open items in the data-model.
- **cascade-summary** — table of what cascades on parent delete.

