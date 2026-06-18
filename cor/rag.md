---
name: cor:rag — Vector retrieval (RAG)
id: 019ed0c156137647bf7faddbd6b0e232
abstract: "Vector / semantic retrieval over Hadron memory: finding nodes by meaning rather than exact keyword. An opt-in, per-memory semantic index built from each node's abstract, its content split into passages, or both; embedding kept up to date in the background so writes never wait on it; and meaning-based, keyword, and blended search modes over a memory, with optional graph expansion around hits. What a memory indexes is the memory's own choice, not the searcher's. The design is ratified but not yet implemented."
abstractOriginHash: 0092d6db
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Vector retrieval (RAG)"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:rag — Vector retrieval (RAG)

**Semantic retrieval** over Hadron memory — finding nodes by *meaning* rather than by
exact keyword — layered on top of each node's
[`abstract`](hrn:node:hadronmemory.com::specs::cor:dmo) and the staleness signal that
tells a reader when that abstract no longer matches the node.

## Features

- **[010 Vector retrieval](hrn:node:hadronmemory.com::specs::cor:rag:010)** — an
  opt-in, per-memory semantic index; the choice of what gets indexed (each node's
  abstract, its content broken into passages, or both); embedding kept up to date in the
  background so writes never wait on it; and meaning-based, keyword, and blended search
  modes over a memory.

## The load-bearing point

Semantic search is a **per-memory, opt-in capability**, not something every memory has
by default — and **what a memory indexes is the memory's own choice**, not the
searcher's. A caller simply asks to "search by meaning"; whether that resolves against
abstracts or content passages is fixed by how the memory was configured. This design is
**settled but not yet shipped** — treat it as the committed contract, not live behavior.

