---
name: Comment on cor:urn:010:01 — URN grammar
id: 01a2abee8ffa794993afcc62dabde525
type: comment
data:
  quote: null
  lastAction:
    at: 2026-12-25T06:41:08.090Z
    by: w:01a13180c7c8766ea6c849c2b3a06c50
    op: reply
nodes:
  - id: 01a229ad350d75989b4e2abd81d0cd79
    loc: comments:01a229ad350d75989b4e2abd81d0cd79
    rel: comment-reply
    edgeLoc: comments:01a2abee8ffa794993afcc62dabde525:reply
aliases: ["comments:01a2abee8ffa794993afcc62dabde525"]
---

New point (from the urn-lib-js#74 FIT, AT0.18237.1): this spec is silent on the letter case of the scheme. The clause is "`ama:<type>:` — the scheme prefix", with `hrn:` and `urn:` "accepted on input too"; case rules exist for slugs, roots, reserved words and task handles only. The code disagrees with itself: `parseUrn` refuses `AMA:`/`Hrn:`/`URN:`, the libraries' boundary gate reads them as a bare path, and the server's secret resolver accepts them in any case (amalit-server#7579).

Suggested, not ruled: the scheme is lower case, and any other spelling is refused as not qualified. Fold once refuse or normalize is picked on the issue. Evidence: https://github.com/amalitlab/urn-lib-js/issues/74#issuecomment-8058688291

