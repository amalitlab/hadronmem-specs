---
name: register
id: 019ed0f5f2f8761e9624f958ab6c92e3
abstract: "Advisory ledger for the loc-as-citation spec corpus: the frozen product + module code table and the retired-number record. Authority is the live nodes — hadron spec register derives the real ledger from them and treats this node as advisory (--check diffs the two). Scheme is product-rooted (cor); module/product codes are frozen once minted."
abstractOriginHash: f53443ea
tags:
  - meta
  - register
---

# Spec register — hadronmemory.com::platform-specs

Advisory ledger for the loc-as-citation spec corpus. **Authority is the live nodes** —
`hadron spec register` computes the real ledger from them and treats this node as advisory
(`spec register --check` diffs the two). This node freezes the human-readable **product + module
code table** and records retirements.

Scheme: **product-rooted** — `<product>:<module>:<feature>:<rule>[:<flow>]`. Features are numbered
in tens (010, 020, …); rules and flows by one. Reserved general-provisions contract slots: product
`<p>:gen`, module `<m>:000`, feature `<m>:<f>:00`.

## Product

| code | product |
|---|---|
| `cor` | Core platform — the cross-cutting contracts every surface (portal, CLI, clients, MCP) consumes |

Surface products `por` (portal) and `cli` (hadron-cli) are reserved for product-specific contracts
but not yet minted; the client SDK code (`cln`) is intentionally **not** reserved (surface may be
retired).

## Reserved contract code

| code | role |
|---|---|
| `gen` | product-level general-provisions contract (e.g. `cor:gen`) |

## Modules (under `cor`)

| code | module |
|---|---|
| `acl` | Access control |
| `agt` | Agents (reserved — root only) |
| `api` | API surface |
| `app` | Apps (reserved — root only) |
| `aut` | Auth and visibility |
| `cht` | Chats |
| `dmo` | Data model |
| `int` | Integrations |
| `rag` | Vector retrieval (RAG) |
| `spc` | Specs (reserved — root only) |
| `urn` | URN scheme |

Product and module codes are **frozen** once minted — never renumber, never repurpose. To replace a
spec, **supersede** it (mint the next free number; the old spec keeps its loc and is tagged
`superseded`).

## Retired numbers

None.

