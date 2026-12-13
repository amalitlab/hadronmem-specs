---
name: cor:agt — Agents
id: 019ed0f3f1fd7149931b25c54425b8be
abstract: "What do the Agent contracts cover? What an Agent does and how it is dressed, cast, instructed, given work and woken. How does an Agent run with no human present? Headless runs (010): an App-plus-optional-user principal and a live kill switch. How do Agents join a team? Team personas (020): a persona is dressing on any Agent, and a Worker is its named casting into an App. How does a task become something an agent host installs? Skills and skill export (030): a task node rendered as instructions. What is an Agent told first? Prompt composition (040): its boot prompt, compiled with its includes resolved, so a worker bind, a chatbot chat and a headless run are each served a compiled prompt, the Agent's, the App's own or a customised worker's, approved before it is served and recorded; built (hadron-server#1772, closed), apart from the CLI's lint display and the App override on ordinary reads. How is work given, matched and scheduled? Agent tasks (050), worker matching and availability (060), host operations (070), the closed set of typed operations a team's host runs, and tickers (080), named wake schedules an App's workers subscribe to. Entity shapes for Agent and its joins live under cor:dmo. Example: a reader asking why Ada's prompt differs from Iris's goes to 040, and to 020 for what a Worker is."
abstractOriginHash: a03513f1
tags:
  - spec
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: Agents
    edgeLoc: cor:agt:Agents:cor
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
    edgeLoc: cor:agt:inherits-the-shared-contract--general-provisions:cor:gen
---

# cor:agt — Agents

Agent domain contracts — the durable rules for agents, and the entities of the agent-team features that live here.

Agent and AppAgent/AgentImport/AgentOrgGrant/AgentSubscription **entity shapes** live in `cor:dmo:050`; the entities of agent tasks, availability for work, host operations and tickers (050–080) live with their features here. Durable *behavioral* agent rules (revisions, editor lock, import resolution, installation policy) will land here.

## Features

- **[[cor:agt:010|010 Headless runs]]** — an agent executing with no human present,
  as a first-class unit: authorized before launch, budgeted while running, recorded end
  to end.
- **[[cor:agt:020|020 Team personas]]** — named AI team members staffed alongside
  humans: persona as dressing on an Agent, Worker as the named casting into an App, and
  the provenance chain a merged PR traces back through.
- **[[cor:agt:030|030 Skills and skill export]]** — a task node rendered as
  instructions an agent host installs and runs: the node is the source of truth, the file
  is derived, and exporting discloses the document without conferring access.
- **[[cor:agt:040|Feature: Prompt composition]]** — what an Agent or a worker is told on
  every surface: its boot prompt, a node whose includes are resolved by compiling it, so
  that a worker bind, a chatbot chat and a headless run are each served a compiled prompt
  and none is composed live (Holger, 2026-10-12, [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9462-01c06b23-vera|team chat #9462]], [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9627-c02b1181-vera|team chat #9627]]); the Agent's,
  an App's own or a customised worker's compiled prompt, in the order its pointers set (Holger, 2026-10-12, [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9615-1ffbb86c-vera|team chat #9615]], [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9619-aa63ff31-vera|team chat #9619]], [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9742-8ea9f7b4-vera|team chat #9742]]); approved before any of them
  is served it (Holger, 2026-10-12, [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9530-c5345345-vera|team chat #9530]], [[hrn:node:hadronmemory.com:hadron-dev-team-shared:chats:team:messages:9775-e8dcd137-vera|team chat #9775]]); and a record of what each session or run
  was given. Built ([hadron-server#1772](https://github.com/hadron-memory/hadron-server/issues/1772), closed 2026-11-13): one resolver serves a worker bind, a chatbot chat and a headless run, and records each as a `ServedPrompt` ([hadron-server#2112](https://github.com/hadron-memory/hadron-server/pull/2112) (e0e0e5dd), [hadron-server#2682](https://github.com/hadron-memory/hadron-server/pull/2682) (12c8a909)), always on since [hadron-server#2725](https://github.com/hadron-memory/hadron-server/pull/2725) (a6f06e43); each rule's Built line says what remains.
- **[[cor:agt:050|Feature: Agent tasks]]** — how a team App assigns work as tasks with an owner
  and an assignee, records what happens to them, and alarms the owners when a task stalls.
- **[[cor:agt:060|Feature: Worker matching and availability]]** — how the platform chooses an
  assignee for a task that has none, and which workers and model families are available for work.
- **[[cor:agt:070|Feature: Host operations]]** — what a host does for a team: registering the
  workers it can launch and running a closed set of typed operations.
- **[[cor:agt:080|Feature: Tickers]]** — named wake schedules a team App owns and its
  workers subscribe to, with the App's cadence floor, live-ticker cap and daily wake budget.
- **[[cor:agt:100|Feature: Channel checks]]** — experimental (hadron-server#2138): workers read
  their team channel on a cadence, and the platform derives whether each one is checking.
- **[[cor:agt:110|cor:agt:110 — The event code register]]** — the codes the platform gives situations an
  agent may need to act on, warn-only warnings, and the Team Agent's register that maps a code to a role task.
- **[[cor:agt:120|Feature: Task integrations]]** — an App's connection to an outside tracker, which
  outside items no task has claimed, and claiming them as tasks unique per external id.
- **[[cor:agt:140|Feature: Account usage and capacity]]** — Proposed (hadron-server#3820): snapshots of each model
  subscription account's usage, the server's projection of its use at reset with what-if, and the token side of adding a worker.
