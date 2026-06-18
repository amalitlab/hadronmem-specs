---
name: What is not yet shipped
id: 019e6163a340752692f40531b5230e5a
description: "Unshipped items in chat/persona/routing: training entries inert, no formal chat-end tool, h-chat-run-persona doesn't pass isTestRun, one edge per turn, substring-based routing matcher, action always ENTER."
tags:
  - spec
  - p3
data:
  version: 0.0.1
nodes:
  - id: 019e615f32107e9e9f43c20f672c7e60
    loc: cor:cht
    rel: "p3: unshipped items in chat/persona/routing — TODOs and known gaps"
  - id: 019e6163a2cd7940a27f9419c058e02b
    loc: cor:cht:040:02
    rel: "p1: 'training entries inert' is the most cited gap here"
---

## What is not yet shipped

- **Training entries are inert at routing time.** See above. They are
  collected but not consulted by the fallback matcher.
- **No formal chat-end tool.** Chats persist until the node is deleted; the
  client decides when to stop calling `h-chat-send`.
- **`h-chat-run-persona` does not pass `isTestRun`.** A test run therefore
  still auto-provisions an AgentSubscription for the persona name. The
  `isTestRun` flag exists on the GraphQL `startChat` mutation but the MCP
  persona-runner does not forward it.
- **One edge per turn.** The edge evaluator breaks after the first firing
  edge; multi-edge fan-out is not supported.
- **Routing matcher is substring-based.** No embeddings, no LLM intent
  classifier; only literal substring matches against `goalSignals` and the
  first three words of `goalDescriptions`.
- **`action` is always `ENTER`.** The route-entry schema has room for other
  actions (`EXIT`, etc.) but only `ENTER` is written today.

