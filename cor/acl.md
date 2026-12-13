---
name: cor:acl — Access Control
id: 019e626f39087ba2b3fd52dd9e008f59
description: Authorization — App scoping (advisory vs strict tools) and per-class memory read/write rules. Distinct from auth (authentication). Top-level branch; chat-host visibility, App scoping, advisory vs strict tools, and memory access rules all live here.
abstract: Authorization — who can read and write what — distinct from authentication (cor:aut, who you are). Covers memory access and ownership (per-class read/write rules for the six memory classes, and the strict single-owner ownership of personal and private memory that no admin bypasses); tool and App scoping (how a request is focused on one App, and advisory tools that union across Apps versus strict tools that require one); chat visibility, which falls through the host memory's per-class rules; action authorization (allow-only rules, default-deny, the delegation ceiling, and roles as rule bundles rather than a bypass); agent action quotas and activation tokens, including the live-budget kill switch and sender-constrained proof-of-possession; the effective-access audit and who may run it; user profile field visibility and the discovery surfaces that must not bypass it; organization visibility, discoverability, and marketplace listing; usage and activity read scoping; admin impersonation as read-only, shared-org-scoped support sessions that never confer the target's identity-scoped data; the graph's entry points (110); scopes, named lenses that narrow a read and never grant (120); governed kinds, runnable tasks, reviews and specs written only through their own operations (130); and grants, a permission a person signs for one holder to perform one registered action in one App (140).
abstractOriginHash: b54f02e9
tags:
  - spec
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: Access Control — App scoping, per-class memory rules, strict ownership, chat visibility
    edgeLoc: cor:acl:Access-Control---App-scoping--per-class-memory-rules--strict-own:cor
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
    edgeLoc: cor:acl:inherits-the-shared-contract--general-provisions:cor:gen
---

# cor:acl — Access Control

Authorization — **who can read and write what**. Distinct from
[[cor:aut|cor:aut]] (authentication: *who you are*).

## Features

- **[[cor:acl:000|000 General provisions]]** — the provisions every feature
  below inherits: authentication separated from authorization, App scoping as focus, and
  the shared accessible-memory predicates.
- **[[cor:acl:010|010 Memory access & ownership]]** —
  per-class read/write rules for the six memory classes; strict single-owner ownership
  of personal and private memory.
- **[[cor:acl:020|020 Tool & app scoping]]** — how a
  request is focused on one App; advisory tools (which union across Apps) vs strict
  tools (which require one).
- **[[cor:acl:030|030 Chat visibility]]** — chat
  visibility falls through the host memory's per-class rules; a richer chat-host model
  is proposed but not yet implemented.
- **[[cor:acl:040|040 Action authorization]]** —
  allow-only rules over a default-deny floor, the delegation ceiling from conjunctive
  chain evaluation, processor secondary gates, and roles as rule bundles rather than a
  ceiling bypass.
- **[[cor:acl:050|050 Agent action quotas & activation tokens]]** —
  two-tier quotas and the headless launch gate; activation-token minting, lifetime and
  live-budget kill switch; and the sender-constrained (proof-of-possession) binding.
- **[[cor:acl:060|060 Effective-access audit]]** — the
  audit that answers what a principal can actually reach, and who is authorized to run
  it.
- **[[cor:acl:070|070 User profile field visibility]]** —
  the per-field visibility matrix on a user profile, and the rule that user discovery
  must not bypass it.
- **[[cor:acl:080|080 Organization visibility and discoverability]]** —
  which organizations are listable, how non-members discover them, the Agent-PUBLIC
  congruence invariant for public resources, and marketplace listing.
- **[[cor:acl:090|090 Usage and activity read scoping]]** —
  who may read usage events and the aggregates over them: own-activity versus
  resource-scoped reads.
- **[[cor:acl:100|100 Admin impersonation]]** —
  read-only, shared-org-scoped support sessions: who may impersonate, why the sessions
  are read-only, why identity-scoped resources stay invisible, and the session record
  as the revocation source of truth.
- **[[cor:acl:110|110 Graph entry points]]** — where a read surface may let a
  caller enter the object graph, and why an entity-typed field is an entry point rather
  than a field.
- **[[cor:acl:120|120 Scopes and the search ladder]]** — a named, ordered set
  of memories that narrows a read: a lens never grants, the ladder decides which view
  answers, and one owner per scope with collisions by precedence.
- **[[cor:acl:130|130 Governed kinds and kind-specific doors]]** — runnable tasks, reviews
  and specs are written only through their own operations; the generic surface is refused
  by what a write produces, not where it lands.
- **[[cor:acl:140|140 Grants]]** — a permission a person signs for one holder to perform one
  registered action, with stated values, in one App: who asks, who issues, who it reaches,
  its lifecycle and the bytes the passkey signs.

## The load-bearing point

Authorization is decided by **what a thing is and who owns it**, not by the role of
whoever is asking. That is why the platform admin bypass, which reaches every other
class, stops dead at personal and private memory — and why every surface that widens
a read (a public branch, a cross-org list, an impersonated session) has to re-derive
the whole field surface it admits rather than leaning on the gate above it.

