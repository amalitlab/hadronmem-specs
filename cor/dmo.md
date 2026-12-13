---
name: cor:dmo — Data Model
id: 019e61808a5c7ea8b7072a1754650517
description: "Root: entities, relationships, addressing (URNs), cross-cutting invariants. Authoritative source is hadron-server/prisma/schema.prisma; this doc is the navigation map, the schema is the contract."
abstract: |
  What is the data model module? The persistent shape of Hadron: the entities, how they relate, how they are addressed via URNs, and the cross-cutting invariants that don't simply fall out of a field's type. Is it the exhaustive field list? No: it is the navigation map and the product-meaning record, what each entity is and the rules that govern it, while the running system carries the authoritative field-by-field shape. What does it contain? General provisions, common shape and invariants (auditability, soft-delete, tenancy and runtime scoping, delete cascades), the node model (sibling ordering, the retrieval-facing abstract and its staleness signal), app membership, identity and org, agents and apps, memory and graph, auth and sessions, ops and integrations, Channels, usage metering, comments, approval, signatures, decisions (questions put to a person whose answers are governed nodes cited by code), and node includes (one node including another node's text by loc or URN, with an optional revision pin and approved and signed settings; boot prompts are the first consumer; built for loc and URN includes; the App override on ordinary reads is deferred, hadron-server#1840). What is the load-bearing point? Inheritance-by-default: a small set of cross-cutting invariants hold everywhere, and each entity spec records only what it is and where it departs from them. Where are callers, access and chats covered? In the companion modules cor:api, cor:acl and cor:aut, and cor:cht. Example: a reader looking for how one node quotes another's text goes to 150 Node includes.
abstractOriginHash: a16c2a5b
tags:
  - spec
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
    edgeLoc: cor:dmo:inherits-the-shared-contract--general-provisions:cor:gen
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: the persistent shape of Hadron — entities, relationships, addressing, cross-cutting invariants
    edgeLoc: cor:dmo:the-persistent-shape-of-Hadron---entities--relationships--addres:cor
---

# cor:dmo — Data Model

The **persistent shape of Hadron**: the entities, how they relate, how they are
addressed (URNs, in [[cor:urn|cor:urn]]), and the
cross-cutting invariants that don't simply fall out of a field's type.

This corpus is the **navigation map and the product-meaning record** — what each entity
*is* and the rules that govern it. The running system carries the exhaustive,
authoritative field-by-field shape; this module captures the non-obvious *what* and
*why*.

## Features

- **[[cor:dmo:000|000 General provisions]]** — the provisions every entity and
  feature below inherits unless it says otherwise, starting with the running system as the
  source of truth.
- **[[cor:dmo:010|010 Common shape & invariants]]** —
  the cross-cutting rules every entity shares: auditability, soft-delete, tenancy and
  runtime scoping, and delete-time cascade behavior.
- **[[cor:dmo:020|020 Node model]]** — the node's
  special behaviors: sibling ordering and the abstract (a node's retrieval-facing
  summary) plus its staleness signal.
- **[[cor:dmo:030|030 App membership]]** — the
  membership and sharing primitives, and what they deliberately decouple (app from
  agent, app membership from org membership, license from memory access).
- **[[cor:dmo:040|040 Identity & org]]** — the identity
  entities: user, organization, membership, invitations, and waitlist.
- **[[cor:dmo:050|050 Agents & apps]]** — the agent and
  app entities and the records that connect them.
- **[[cor:dmo:060|060 Memory & graph]]** — the memory,
  node, edge, and asset entities that make up the knowledge graph.
- **[[cor:dmo:070|070 Auth & sessions]]** — the
  credential, session, and auth-code entities behind sign-in and access.
- **[[cor:dmo:080|080 Ops & integrations]]** — the
  operational and integration records: logs, usage, and external connections.
- **[[cor:dmo:090|090 Channels]]** — the durable, ordered message stream at a
  reserved address: an entity rather than a node, created eagerly with its root, owning
  and protecting its address.
- **[[cor:dmo:100|100 Usage metering and AI credits]]** — *superseded (2026-11-20) by
  [[cor:dmo:170|cor:dmo:170]]; do not apply.*
- **[[cor:dmo:110|110 Comments]]** — comments and their threads on a node: written only by
  those who may write the target's memory, and kept without revision history.
- **[[cor:dmo:120|120 Approval]]** — recording who approved exactly which content of
  a node, by a hash of that content.
- **[[cor:dmo:130|130 Signatures]]** — a person signing a node's current content with a passkey,
  so readers can see who signed exactly this content; separate from approval.
- **[[cor:dmo:140|Feature: Questions]]** — a question put to a person, with options and a
  recommendation, whose answer is kept as a governed node that people and agents cite by
  its code and rely on only while decided (Holger, 2026-10-06, AO Q12; parts confirmed
  2026-11-02, rulings 0073 and 0074) *(partly built: see each part)*.
- **[[cor:dmo:150|Feature: Node includes]]** — one node including another node's text, by
  loc in the same memory or by URN in any memory, with an optional revision pin and
  `approved` and `signed` settings written in the tag: a general mechanism any node type
  or role may use, whose first consumer is the boot prompt (Holger, 2026-10-12,
  [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9154-303aa1fa-vera|team chat #9154]], [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9403-b0f64ddc-vera|team chat #9403]], [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9538-9f818946-vera|team chat #9538]]) *(built for loc and URN includes, on every read and in a boot prompt's compile;
  the App override on ordinary reads is deferred, [hadron-server#1840](https://github.com/hadron-memory/hadron-server/issues/1840))*.
- **[[cor:dmo:170|Feature: Usage metering and AI credits]]** — every unit of AI spend priced
  when it is recorded and attributed to a billable account, with an append-only credit ledger
  per account; only platform-key spend is charged, and metering never blocks the work it
  measures (Holger, 2026-11-20; replaces cor:dmo:100).

## The load-bearing point

The data model is **inheritance-by-default**: a small set of cross-cutting invariants
(010) hold everywhere, and each entity spec records only what it *is* and where it
**departs** from those defaults. Companion modules cover what callers do to these
entities ([[cor:api|cor:api]]), who may see and write
them ([[cor:acl|cor:acl]] /
[[cor:aut|cor:aut]]), and how chats are organized on
top of nodes ([[cor:cht|cor:cht]]).

