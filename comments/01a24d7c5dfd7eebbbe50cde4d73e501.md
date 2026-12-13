---
name: "Comment on Rule: Finishing a task ends its assignee's session unless the task says otherwise [cor:agt:050:10]"
id: 01a24d7c5dfd7eebbbe50cde4d73e501
type: comment
data:
  quote: for a worker whose Agent is short-lived
  lastAction:
    at: 2026-12-06T22:32:05.885Z
    by: w:01a13180c7c8766ea6c849c2b3a06c50
    op: create
nodes:
  - id: 01a11a5a159c7383946d609fa603d4f6
    loc: cor:agt:050:10
    rel: comment-anchor
    edgeLoc: comments:01a24d7c5dfd7eebbbe50cde4d73e501:anchor
---

**The lifecycle is per Agent only; raised by the FIT on hadron-server#6189.**

The short-lived paragraph says "for a worker whose Agent is short-lived" (cor:agt:070:08's no-task start has the same shape, keyed on "a held worker whose Agent is long-lived"). hadron-server#6189 asks for a per-worker override (LONG_LIVED / SHORT_LIVED / follow the Agent). No ruling covers it.

If Holger rules for an override:
- this rule and 070:08 should read "a worker whose lifecycle is short-lived", with the override's precedence defined once, in the lifecycle's own spec, which doesn't exist yet;
- the leave-alone sentence should also say that the sweep never restarts a leave-alone worker, so leave-alone keeps a worker from being stopped but does not keep it running.

Until then, no change.

