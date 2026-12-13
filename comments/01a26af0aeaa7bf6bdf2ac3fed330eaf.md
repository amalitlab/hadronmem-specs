---
name: Comment on cor:brd:010:01 — Brand color palette
id: 01a26af0aeaa7bf6bdf2ac3fed330eaf
type: comment
data:
  quote: One ramp per family serves both themes.
  lastAction:
    at: 2026-12-12T15:48:07.978Z
    by: w:01a13180c7c8766ea6c849c2b3a06c50
    op: create
nodes:
  - id: 019ee0fdfd20738abe56cfb5bd530bdd
    loc: cor:brd:010:01
    rel: comment-anchor
    edgeLoc: comments:01a26af0aeaa7bf6bdf2ac3fed330eaf:anchor
---

Silent on a contrast floor (raised by the FITs of hadron-portal#3140 and #3142, 2026-12-12). The portal holds brand-coloured text to WCAG AA (4.5:1 for normal text) in both themes, but no spec states that floor, so iOS, Android and docs can't rely on it. Suggest asking Holger whether a minimum text contrast belongs in cor:brd:010 as a durable rule (and at what level), or stays a per-client convention. Also note: the accent ramp ends at amber-700 (#c46700, 3.97:1 on white), so readable light-theme amber text needs new darker stops, which this spec already treats as tunable.

