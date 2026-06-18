---
name: cor:int — Integrations
id: 019ed0c153ad7ec4913129c5d938098d
abstract: Integrations — how Hadron connects to external systems and keeps a memory in step with them. A memory may be backed by an external source repository whose authored tree the platform mirrors into the memory's nodes and edges; the repository is the source of truth and the memory is its mirror. Other connections, such as an external mailbox feeding a memory, are governed by their own product specs and only consume the connection an integration provides.
abstractOriginHash: bc801fc0
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Integrations"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:int — Integrations

How Hadron connects to **external systems** — the contracts for bringing data in
from, and keeping it in step with, sources that live outside the platform.

## Features

- **[010 Repository sync](hrn:node:hadronmemory.com::specs::cor:int:010)** — a memory
  can be backed by an external source repository: Hadron mirrors that repository's
  authored tree into the memory's nodes and edges, keeping the memory in step with the
  source on each sync.

## The load-bearing point

An integration is a **bridge to an outside system**, not a feature of the memory
itself. Today the one shipped bridge is source-repository sync, where the **repository
is the authority** and the memory mirrors it. Other connections (e.g. an external
mailbox feeding a memory) are governed by their own product specs and only *consume*
the connection an integration provides.

