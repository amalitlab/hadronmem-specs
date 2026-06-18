---
name: cor:api — API Surface
id: 019e617b8dbb791cad0efc0b39864e87
description: "Root: two transports (MCP at POST /mcp, GraphQL at POST /graphql) with shared AuthContext. No GraphQL Subscription type."
abstract: "The callable API surface: everything a caller can invoke across two transports that resolve to one shared authorization context. The MCP tool transport (every tool prefixed h-) is the surface AI agents drive; the GraphQL request endpoint exposes the full query and mutation surface that the portal and direct integrations drive. Both reach the same per-caller access, so a caller's reachable surface is identical on either transport and only the call shape differs. There is no live-data subscription surface — callers poll or re-query. Covers the GraphQL query/mutation catalog, the MCP h-* tool catalog and its scoping levels, the sign-in/consent auth entry points, the bounded batch read, and cross-entity global search."
abstractOriginHash: 52b2eb62
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: API surface — two transports (MCP, GraphQL) sharing one AuthContext; no Subscription type"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:api — API Surface

**What it governs.** Everything a caller can invoke, across **two transports that share one authorization context**. Distinct from [`cor:aut`](hrn:node:hadronmemory.com::specs::cor:aut) (authentication: *who you are*) and [`cor:acl`](hrn:node:hadronmemory.com::specs::cor:acl) (authorization: *who may reach what*) — this is the *call surface* those rules are enforced on.

- **MCP** — a session-based tool transport; every tool is prefixed `h-`. This is the surface AI agents drive.
- **GraphQL** — a single request endpoint exposing the full query and mutation surface; this is what the portal and direct integrations drive.

Both transports resolve a request to the **same authorization context** (the acting user, client, App, organization, and roles), so a caller's reachable surface is identical whichever transport they use; only the *call shape* differs. See [`cor:aut`](hrn:node:hadronmemory.com::specs::cor:aut) for who gets which of those identity fields.

There is **no live-data subscription surface** — a caller polls or re-queries; nothing pushes. (A memory does carry a cross-organization access grant that is named like a "subscription", but that is a sharing relationship, not a live feed.)

## Features

- **[010 GraphQL](hrn:node:hadronmemory.com::specs::cor:api:010)** — the full query +
  mutation surface and the cross-cutting URN-qualification and access rules that apply
  to all of it.
- **[020 MCP tools](hrn:node:hadronmemory.com::specs::cor:api:020)** — the `h-*` tool
  catalog AI agents call, the scoping levels each tool carries, and how node abstracts
  surface across the read tools.
- **[030 Auth entry points](hrn:node:hadronmemory.com::specs::cor:api:030)** — the
  endpoints that run the sign-in / consent handshake before a caller ever reaches the
  two transports above.
- **[040 Batch read](hrn:node:hadronmemory.com::specs::cor:api:040)** — one bounded call
  that returns full node bodies for a known set or subtree, so callers stop issuing
  one read per node.
- **[050 Global search](hrn:node:hadronmemory.com::specs::cor:api:050)** — one
  cross-entity query that finds any addressable Hadron entity from a single input.

