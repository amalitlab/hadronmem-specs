---
name: Notable open items (data-model)
id: 019e61825bb872caaa4fcf98fe82e241
description: "Open items: App↔Agent memory auto-grant gap (hadron-server#115); several enum-shaped String columns to tighten; legacy/superseded enums (SubscriptionType, AppType, AgentType); transient URN-migration columns to drop post-FR-032. (Private-class creation shipped via spec 034; MemoryVisibility prune + Memory.type removal shipped via spec 035.)"
tags:
  - spec
  - p3
data:
  version: 0.0.1
nodes:
  - id: 019e626f394b7abf9ff9f57cd9d72ecf
    loc: data-model:entities
    rel: "p3: notable open items in data-model (auto-grant gap, private-class creation, enum tightening, transient URN columns)"
---

## Notable open items

- **App↔Agent memory auto-grant gap** (hadron-server#115): the spec called for the Agent↔Memory gate
  to auto-grant app-class memories where `memory.appId = App.id`; today an explicit
  `AgentMemoryItem` row is still required.
- **`personal`/`private` are now user-creatable + owner-only** via `createMemory` (spec 034,
  hadron-server #242 — superseded the spec-030 Draft plan; free-standing or app-scoped). The
  visibility-enum cleanup ([[dev::handoffs:2026-06-07-visibility-enum-cleanup]]) **shipped via spec
  035**: `MemoryVisibility.PERSONAL`/`PRIVATE` dropped, `Memory.visibility` nullable, `Memory.type` +
  `MemoryType` removed, and `Agent.visibility` split onto its own `AgentVisibility` enum. Still
  deferred: truly org-less memories; honor `MemoryShare` grantees on the GraphQL read surfaces;
  encryption-at-rest.
- **Several enum-shaped columns typed as `String`**: `Node.nodeType`, `UsageEvent.type`,
  `AgentMemoryItem.role`, `AppMember.role`, `MemoryLicense.licenseType`. Tightening to Prisma enums
  is reserved for cleanup specs.
- **Several enums declared but unreferenced or partially superseded**: `SubscriptionType` (reserved
  for marketplace-licensing), `AppType` (deprecated in favor of `surfaces`), `AgentType` (largely
  legacy post-008). (`MemoryType` was removed by spec 035 — branch on `class`.)
- **Transient URN-migration columns**: `Memory.urnNormalizedAt`, `Agent.urnNormalizedAt`,
  `App.urnNormalizedAt` + `*urnMigrationFailedReason` are gated to be dropped post-FR-032 migration.

