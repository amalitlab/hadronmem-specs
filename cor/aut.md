---
name: cor:aut — Auth and Visibility
id: 019ed0c14a907a82bb9b1e7e5367154c
abstract: Authentication — who you are — and the request scope a caller runs in, distinct from authorization (who may read and write what, covered separately). Spans how a caller proves their identity on the platform's programmatic surfaces (the accepted access credentials, the identity context every request carries, and the deliberate exclusion of browser cookies); how one account is worn in different runtime postures and how a session bounds a unit of agent work; and the sign-in flows that mint credentials together with the production network-trust posture they depend on.
abstractOriginHash: 996171c0
tags:
  - spec
  - p0
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: "p0: Auth and Visibility"
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
---

# cor:aut — Auth and Visibility

Authentication — **who you are** — and the request scope a caller runs in. Distinct
from [`cor:acl`](hrn:node:hadronmemory.com::specs::cor:acl) (authorization: *who may
read and write what*).

## Features

- **[010 Authentication](hrn:node:hadronmemory.com::specs::cor:aut:010)** — how a
  caller proves who they are: the kinds of access credential the platform accepts, the
  identity context every request carries, and the deliberate boundary that keeps
  browser cookies out of the programmatic surface.
- **[020 Identity & sessions](hrn:node:hadronmemory.com::specs::cor:aut:020)** — one
  account, many runtime postures; and the session as a unit of agent work, including
  how long credentials and sessions stay valid.
- **[030 Sign-in flows](hrn:node:hadronmemory.com::specs::cor:aut:030)** — the ways a
  person or client obtains a Hadron credential (social sign-in, email magic link, the
  standards-based authorization flow for third-party clients, and a self-service key),
  plus the production network-trust posture they depend on.

