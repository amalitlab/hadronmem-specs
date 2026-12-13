---
name: "node get --json is the rendered body: never edit a spec from it"
id: 01a1dbacf19e7170b112ed1d4dc1666d
description: Scripted spec edits from node get --json drop the {{=<% %>=}} switch line; use spec get --body-only
---

# node get --json returns the RENDERED body: never edit a spec from it

**Symptom.** A scripted `hadron spec edit --content-file` built from `hadron node get <urn> --json`'s `content` silently drops the `{{=<% %>=}}` delimiter-switch line that specs quoting template syntax carry near the top (cor:agt:040:15, cor:agt:040:16, cor:dmo:150, cor:dmo:150:08 on 2026-11-14). The other `{{…}}` survive, and once the switch line is gone they **render as live templates**. The only signal: `spec edit` prints `body: N → N-1 lines` and `warning: the new body drops K template ...`.

**Cause.** `node get` renders by default; its JSON says `"rendered": true`. Only `--raw` / `--body-only` (or `hadron spec get --body-only`) return the stored body.

**Rule.** Build any edit from `hadron spec get <cit> --body-only` (byte for byte). Take metadata (role, abstract) from `node get --json` if you need it, never the body. Treat a `drops N template` warning as a failed edit.

**Repair.** `hadron node revision list <urn> --json`: the newest revision is the body your edit replaced (its `content` is stored, raw). Re-apply the change to it and write it back.

Found by Vera, 2026-11-14, during the hadron-server#4209 coordinator rewrite.

