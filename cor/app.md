---
name: cor:app — Apps
id: 019ed0f3f39c7102833c7b02fd75cf6e
abstract: App domain contracts (installation, membership, multi-agent dispatch, app lifecycle). Reserved module root; populate as app-specific platform rules are written. Entity shapes for App and its joins live under cor:dmo; per-class App access lives in cor:acl.
abstractOriginHash: 233c2bb2
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Apps"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:app — Apps

App domain contracts. Reserved root — no features yet.

App / AppAgent / AppMember / AppKey **entity shapes** live in `cor:dmo:050`; App access rules live in `cor:acl`. Durable *behavioral* app rules (install/uninstall lifecycle, multi-agent dispatch, membership policy) will land here.
