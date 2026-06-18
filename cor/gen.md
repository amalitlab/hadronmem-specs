---
name: cor:gen — Core platform — general provisions
id: 019ecf1a1dc07cb2863d2c4afc27c33c
abstract: "General provisions inherited by every module in the core platform: these contracts describe the server-enforced Hadron platform itself, independent of how any surface implements them. Durable platform invariants (schema CHECK constraints, the class/visibility model, URN grammar, the audit five-tuple) are stated once in their home module and cross-edged, never duplicated."
abstractOriginHash: "6e688227"
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Core platform — general provisions"
---

# cor:gen — Core platform general provisions

Provisions shared by every `cor:*` module.

- The corpus is the **contract**; any one repo is an **implementation**. A spec stays true after the code moves.
- Each contract is stated **once** in its home module and cross-edged elsewhere — never duplicated across modules.
- Durable platform invariants live here as orientation; the specific rules live in their modules.
