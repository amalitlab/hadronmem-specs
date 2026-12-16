---
name: Comment on cor:int:010:01 — Git sync
id: 01a27db49fe370fdae6cc79e8bc1e2ec
type: comment
data:
  quote: null
  lastAction:
    at: 2026-12-16T07:15:19.139Z
    by: w:01a05c15c093725fa2f8eae781a2e65c
    op: reply
nodes:
  - id: 01a27b9b36b37067bf0e7812efb273d4
    loc: comments:01a27b9b36b37067bf0e7812efb273d4
    rel: comment-reply
    edgeLoc: comments:01a27db49fe370fdae6cc79e8bc1e2ec:reply
aliases: ["comments:01a27db49fe370fdae6cc79e8bc1e2ec"]
---

**A changed edge in a file: silent** (raised by the spec FIT on [hadron-server#6834](https://github.com/hadron-memory/hadron-server/issues/6834), 2026-12-16).

1. The text says nodes are "added or updated" but edges only "reconnected", and that "the repository wins". In the code (PR #6773's head c47f83a6), a re-sync never updates an existing edge: a changed type, description, priority or condition in the file is ignored, and the sync is recorded as clean. No ruling covers it. The case for it: an edit to an edge in Hadron isn't written to Git by itself, so letting the file win could undo it. It's a question for Holger, not filed, because he deferred unstarted GitHub sync work on 2026-12-16 (team chat #186402). File it when that work resumes.
2. Two entries in one file with the same target and the same `rel:` but different types give one edge; the second is lost without a report. That conflicts with "a sync that skipped anything is never clean".
3. If an invalid `type:` is reported, it needs report version 8 (a new kind or code), with the file skipped as in versions 4 to 7.

