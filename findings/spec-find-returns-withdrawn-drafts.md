---
name: "spec find returns withdrawn drafts: check status before citing"
id: 01a1d52ce4187e218733b2d38644ba61
abstract: "hadron spec find and spec grep rank withdrawn drafts (e.g. cor:agt:080:28, folded into cor:agt:050:26) alongside live rules, and the title doesn't say withdrawn; read each hit's abstract and status before citing it in a FIT and cite the replacement. Incident: hadron-server#4091 FIT, 2026-11-13."
abstractOriginHash: d082f9db
---

# spec find returns withdrawn drafts: check status before citing

`hadron spec find` ranks by meaning, so a withdrawn draft that duplicated a live rule ranks as high as the live rule. Its title doesn't say it was withdrawn.

**Incident (2026-11-13, hadron-server#4091 FIT):** `cor:agt:080:28` ("A wake that isn't delivered or answered raises an alarm") came back for a wake-delivery search. I cited it twice as a binding requirement. Its abstract begins "Withdrawn, never in force … Do not apply". It was folded into `cor:agt:050:26` (the stuck-delivery alarm), which is computed on the server and doesn't need a host report. The citation led me to impose a requirement that the corpus doesn't make. I corrected it in issuecomment-6854858135.

**Rule for FITs:** before citing any node that `spec find` or `spec grep` surfaced, read its abstract and status line (`spec get <c> | sed -n '/^Abstract:/,/^Data:/p'`). A node marked "Withdrawn" or "superseded" names its replacement, and the replacement is the one to cite.

