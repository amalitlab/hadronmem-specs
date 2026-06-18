---
name: cor:urn — URN scheme
id: 019ed0c151587a4fb81fe1f516db3f08
abstract: "The URN scheme — Hadron's human-stable, globally addressable names for everything externally referable: organizations, memories, agents, apps, nodes, assets. A URN is the public identity that stays valid across renames and rewrites; the opaque internal database key is never exposed. Covers how a URN is spelled and read (its grammar, type prefixes, and per-entity shapes) and the safety rules every URN input must satisfy at the platform's edge so a reference resolves to exactly one entity or is cleanly rejected, with nothing guessed from context."
abstractOriginHash: b1a86be0
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: URN scheme"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:urn — URN scheme

A **URN** is Hadron's human-stable, globally addressable name for anything that can be
referred to from outside — an organization, a memory, an agent, an app, a node, an
asset. It is the **public identity**; an entity's internal database key is never
exposed.

## Features

- **[010 URN grammar & safety](hrn:node:hadronmemory.com::specs::cor:urn:010)** — how a
  URN is spelled (its punctuation, the optional type prefix, the per-entity shapes, and
  the registry of reserved type words), and the safety rules every URN input must obey
  at the platform's edge.

## The load-bearing point

A URN is a **permanent, human-meaningful handle** that stays valid across renames and
rewrites — distinct from the opaque internal key the database uses. Because callers pass
URNs in at every boundary, the **grammar** (how a URN is read) and the **safety rules**
(what inputs are accepted) are a single contract: get either wrong and a reference
either fails to resolve or resolves to the wrong thing.

