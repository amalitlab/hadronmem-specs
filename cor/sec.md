---
name: cor:sec — Secret store
id: 019f63fb6aaa7049830063db0493b3d4
abstract: |
  Who may hold what secret — and the module now spans two opposite custody models. PLATFORM-HELD (cor:sec:010-030): The secret store is Hadron's general, owner-scoped registry of named secrets — encrypted at rest under the platform key and resolved for a run by a most-specific-first cascade. Its features cover the registry itself (the Secret entity, its extensible kinds, and value-write-only redaction), how a bare name resolves to a value and who is entitled to manage or use one (the CSS cascade and the owner authorization matrix), and the load-bearing read-versus-inject contract that decides whether a resolved value reaches the agent/model or is injected server-side into a capability tool. The first consumer is authenticated web-page monitoring (cor:web:030); the first typed kind is webfetch-auth, whose credential is bound to an origin/path prefix asserted at use. App-owned secrets (cor:sec:010:03-05, 060-070) are platform-held under per-App keys, and nobody reads one back directly: a value leaves only through a read client (cor:sec:060), a person's passkey-signed grant to one holder; protection (cor:sec:070) puts a secret's changes in a person's hands. CALLER-HELD (cor:sec:040): the key to an encrypted memory, which the platform never stores and cannot recover; it exists to keep the platform out rather than to authenticate outward, and nothing in it inherits the recoverability of the platform-held features. OUTSIDE BOTH (cor:sec:050): a customer's consumer AI-subscription credentials, which Hadron never routes through, holds or depends on, as distinct from provider API keys, which it may hold.
abstractOriginHash: 6022a3e2
tags:
  - spec
data:
  version: 0.0.1
nodes:
  - id: 019ecf1a1d007e2ba0fdaab3449a4d9c
    loc: cor
    rel: Secret store
    edgeLoc: cor:sec:Secret-store:cor
  - id: 019ecf1a1dc07cb2863d2c4afc27c33c
    loc: cor:gen
    rel: inherits the shared contract (general provisions)
    edgeLoc: cor:sec:inherits-the-shared-contract--general-provisions:cor:gen
---

# cor:sec — Secret store

This module answers **who may hold what secret**, and it now carries **two custody
models that are opposite on exactly that axis**.

**Platform-held** ([[cor:sec:010|cor:sec:010]]–[[cor:sec:030|cor:sec:030]], [[cor:sec:060|cor:sec:060]]–[[cor:sec:070|cor:sec:070]]): a general, **owner-scoped** store of named secrets, encrypted at rest and recoverable by Hadron. It has two paths in. **Org and user secrets** are encrypted under the platform key, resolved for a run by a **most-specific-first cascade** (the run's user, then its org), and used two ways: **read** into an agent's context or **injected** server-side into a capability tool. Their purpose is to authenticate **outward**. **App secrets** are encrypted under their App's own data key, never join that cascade, and are reached only through a read client, by reveal or by use ([[cor:sec:060|cor:sec:060]]).

**Caller-held** ([[cor:sec:040|cor:sec:040]]): the key to an encrypted memory, which
the platform **never stores and cannot recover**. Its purpose is to keep the platform
**out**. Nothing in it inherits the recoverability of the features above. The first consumer is authenticated web-page monitoring
([[cor:web:030|cor:web:030]]).

## Features

- [[cor:sec:000|cor:sec:000]] — **General provisions**: what a secret is, and the
  owner scoping every feature below inherits.
- [[cor:sec:010|cor:sec:010]] — **The Secret
  registry**: the `Secret` entity, its extensible `kind`,
  redaction-by-construction, and the `webfetch-auth` kind.
- [[cor:sec:020|cor:sec:020]] — **Resolution
  and access**: the CSS cascade for org and user secrets (user → org; App secrets are never in it) and the owner
  authorization matrix.
- [[cor:sec:030|cor:sec:030]] — **Read versus
  inject**: whether a resolved value reaches the model or is injected
  server-side (mandatory for untrusted-content tools).
- [[cor:sec:040|cor:sec:040]] — **Memory encryption**: caller-held
  keys for an encrypted memory — who holds the key, what the envelope covers, how a key
  is supplied, and what encryption costs.
- [[cor:sec:050|cor:sec:050]] — **Credentials Hadron never holds**: a customer's
  consumer AI-subscription credentials, which neither custody model may contain; provider
  API keys are a different, permitted thing.
- [[cor:sec:060|cor:sec:060]] — **Read clients**: the only way an App-owned
  secret's value leaves the server. A client is one grant, signed with a person's passkey,
  for one holder and one secret. It either reveals the value or lets a run use it by
  reference.
- [[cor:sec:070|cor:sec:070]] — **Protection**: a protected App secret changes only by a
  person's hand, through a change request, and its read client's issuer may not be its person holder.

