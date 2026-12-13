---
name: cor:api — API Surface
id: 019e617b8dbb791cad0efc0b39864e87
description: "Root: two transports (MCP at POST /mcp, GraphQL at POST /graphql) with shared AuthContext. No GraphQL Subscription type."
abstract: "The callable API surface: everything a caller can invoke across two transports that resolve to one shared authorization context. The MCP tool transport (every tool prefixed h-) is the surface AI agents drive; the GraphQL request endpoint exposes the full query and mutation surface that the portal and direct integrations drive. Both reach the same per-caller access, so a caller's reachable surface is identical on either transport and only the call shape differs. There is no live-data subscription surface — callers poll or re-query. Covers the GraphQL query/mutation catalog, the MCP hadron_* tool catalog and its scoping levels, the sign-in/consent auth entry points, the bounded batch read, and cross-entity global search."
abstractOriginHash: 177d99b8
tags:
  - spec
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: API surface — two transports (MCP and GraphQL) sharing one identity context; no subscriptions
    edgeLoc: cor:api:API-surface---two-transports--MCP-and-GraphQL--sharing-one-ident:cor
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
    edgeLoc: cor:api:inherits-the-shared-contract--general-provisions:cor:gen
---

# cor:api — API Surface

**What it governs.** Everything a caller can invoke, across **two transports that share one authorization context**. Distinct from [[cor:aut|cor:aut]] (authentication: *who you are*) and [[cor:acl|cor:acl]] (authorization: *who may reach what*) — this is the *call surface* those rules are enforced on.

- **MCP** — a session-based tool transport; every tool is prefixed `h-`. This is the surface AI agents drive.
- **GraphQL** — a single request endpoint exposing the full query and mutation surface; this is what the portal and direct integrations drive.

Both transports resolve a request to the **same authorization context** (the acting user, client, App, organization, and roles), so a caller's reachable surface is identical whichever transport they use; only the *call shape* differs. See [[cor:aut|cor:aut]] for who gets which of those identity fields.

There is **no live-data subscription surface** — a caller polls or re-queries; nothing pushes. (A memory does carry a cross-organization access grant that is named like a "subscription", but that is a sharing relationship, not a live feed.)

## Features

- **[[cor:api:000|000 General provisions]]** — the provisions every feature below
  inherits: two transports resolving to one shared authorization context, so the surfaces
  never grant different access and only the call shape differs.
- **[[cor:api:010|010 GraphQL]]** — the full query +
  mutation surface and the cross-cutting URN-qualification and access rules that apply
  to all of it.
- **[[cor:api:020|020 MCP tools]]** — the `hadron_*` tool
  catalog AI agents call, the scoping levels each tool carries, and how node abstracts
  surface across the read tools.
- **[[cor:api:030|030 Auth entry points]]** — the
  endpoints that run the sign-in / consent handshake before a caller ever reaches the
  two transports above.
- **[[cor:api:040|040 Batch read]]** — one bounded call
  that returns full node bodies for a known set or subtree, so callers stop issuing
  one read per node.
- **[[cor:api:050|050 Global search]]** — one
  cross-entity query that finds any addressable Hadron entity from a single input.
- **[[cor:api:060|060 Run task by name]]** — resolve and
  run a runnable node by loose task + memory name, without a fully-qualified URN.
- **[[cor:api:070|070 Node merge]]** — fold one node into
  another: combine selected fields, transfer the source's edges, and optionally delete the
  source.
- **[[cor:api:080|080 Memory merge]]** — fold one memory into
  another: same-loc nodes merge node-wise, the rest relocate, and the emptied source is
  optionally deleted.
- **[[cor:api:090|090 Node search]]** — the single query that retrieves nodes by
  relevance or by structured filter, across keyword, vector, hybrid and regex modes, over
  one shared engine.
- **[[cor:api:100|100 Organization-scoped resource queries]]** — what the user-facing
  find-many queries return by default across a caller's organizations, and how an active
  organization narrows them.
- **[[cor:api:110|110 Graph view fetch]]** — the two slim paginated queries a node-link
  graph renders from, rather than hydrating full nodes with their edges.
- **[[cor:api:120|120 Uniform entity read surface]]** — the find-one / find-many shape
  every externally addressable entity exposes, and the ref that takes a primary key or a
  fully-qualified URN.
- **[[cor:api:130|130 Node import]]** — bringing external content, platform-fetched or
  client-captured, into a knowledge node as sanitized Markdown.
- **[[cor:api:140|140 Entity reference arguments]]** — the PK-or-URN contract for an
  argument that names an existing entity, extended from reads to writes.
- **[[cor:api:150|150 Memory clone]]** — deep-copying a memory into a new memory named
  by a target URN, rewriting source references and leaving the source untouched.
- **[[cor:api:160|160 Memory extract]]** — lifting a parent node and its loc-subtree
  into a NEW memory, rebased to that memory's root, by copy or by move.
- **[[cor:api:170|170 Object store]]** — the legible sugar surface over structured
  storage: an object IS a node, and each operation is a projection onto the node surface.
- **[[cor:api:180|180 Cross-entity URN resolution]]** — turning any fully-qualified URN
  into the entity's kind plus the identifiers that address its canonical location.
- **[[cor:api:190|190 Node move]]** — relocating a node and its loc-subtree within or
  across memories while every stable id survives, so edges keep resolving.
- **[[cor:api:200|200 Set-valued scope arguments]]** — the read-side plural of an entity
  reference: one answer computed across a named SET of resources.
- **[[cor:api:210|210 Partial-update write semantics]]** — what the PRESENCE of an input
  field means on an update mutation, as distinct from its value.
- **[[cor:api:220|220 Surface capability discovery]]** — how a client learns what the
  deployment in front of it can actually do, without inferring it from a version number.
- **[[cor:api:230|230 Portal deep links on read surfaces]]** — how a read surface hands
  back a ready-made link into the web UI, so no client assembles one from an id.
- **[[cor:api:240|240 Surface parity]]** — where a rule that decides an outcome may be
  implemented, and which surfaces are expected to cover what.
- **[[cor:api:260|260 Error responses]]** — what a caller gets when a call fails: a typed
  refusal keeps its message; every other error is one generic code and a request id.
- **[[cor:api:270|270 Readiness]]** — `GET /ready`: whether the server has finished starting and can
  serve, separate from the `/health` liveness check.
- **[[cor:api:280|280 Memory health report]]** — when a memory counts as structurally healthy:
  every check ran and none found a problem; informational declarations never fail it.
- **[[cor:api:290|290 Memory config templates]]** — reusable config rules applied to memories:
  applying one template to a list of memories, with a report for each memory.
