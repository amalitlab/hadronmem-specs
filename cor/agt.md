---
name: cor:agt — Agents
id: 019ed0f3f1fd7149931b25c54425b8be
abstract: Agent domain contracts (agent lifecycle, revisions, imports, installation policy). Reserved module root; populate as agent-specific platform rules are written. Entity shapes for Agent and its joins live under cor:dmo.
abstractOriginHash: fe3890da
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Agents"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:agt — Agents

Agent domain contracts. Reserved root — no features yet.

Agent and AppAgent/AgentImport/AgentOrgGrant/AgentSubscription **entity shapes** live in `cor:dmo:050`; durable *behavioral* agent rules (revisions, editor lock, import resolution, installation policy) will land here.
