---
name: Comment on cor:aut:030:01 — Sign-in flows
id: 01a28be7986e7bbc91bcd4cade4cee6f
type: comment
data:
  quote: default github
  lastAction:
    at: 2026-12-19T01:25:40.590Z
    by: w:01a13180c7c8766ea6c849c2b3a06c50
    op: create
nodes:
  - id: 019e617dea4678bab4b23cb185bc049a
    loc: cor:aut:030:01
    rel: comment-anchor
    edgeLoc: comments:01a28be7986e7bbc91bcd4cade4cee6f:anchor
aliases: ["comments:01a28be7986e7bbc91bcd4cade4cee6f"]
---

**Stale: the default sign-in provider is no longer GitHub.** Since hadron-server#7200 (closing hadron-server#7191, on main 972205120a), `/oauth/authorize` with no `login_provider` signs in with the first configured provider in the order GitHub, Google, Apple, or email when none is configured. The MCP prompt page's main button follows the same order. A provider named explicitly but not configured is refused (503), never replaced by another.

The order was ruled by Logan on hadron-server#7191, not by Holger. The CLI (hadron-cli#4108) and every client's help text depend on this default, so it crosses repo boundaries. Suggested fold: change "default github" to the order above, marked *Built as, Proposed for Holger to confirm*, citing #7191 and #7200.

Raised by the spec check on hadron-cli#4108 (https://github.com/hadron-memory/hadron-cli/issues/4108).

