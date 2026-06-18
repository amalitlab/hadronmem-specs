---
name: cor:acl — Access Control
id: 019e626f39087ba2b3fd52dd9e008f59
description: Authorization — App scoping (advisory vs strict tools) and per-class memory read/write rules. Distinct from auth (authentication). Top-level branch; chat-host visibility, App scoping, advisory vs strict tools, and memory access rules all live here.
abstract: Authorization — who can read and write what — distinct from authentication. Covers App scoping (how a request is focused on a single App; advisory vs strict tools), per-class memory read/write rules, strict single-owner ownership of personal and private memory, and chat-host visibility.
abstractOriginHash: 25a6d7fb
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Access Control — App scoping, per-class memory rules, strict ownership, chat visibility"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:acl — Access Control

Authorization — **who can read and write what**. Distinct from
[`cor:aut`](hrn:node:hadronmemory.com::specs::cor:aut) (authentication: *who you are*).

## Features

- **[010 Memory access & ownership](hrn:node:hadronmemory.com::specs::cor:acl:010)** —
  per-class read/write rules for the six memory classes; strict single-owner ownership
  of personal and private memory.
- **[020 Tool & app scoping](hrn:node:hadronmemory.com::specs::cor:acl:020)** — how a
  request is focused on one App; advisory tools (which union across Apps) vs strict
  tools (which require one).
- **[030 Chat visibility](hrn:node:hadronmemory.com::specs::cor:acl:030)** — chat
  visibility falls through the host memory's per-class rules; a richer chat-host model
  is proposed but not yet implemented.

