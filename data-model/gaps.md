---
name: Known gaps (auth/data-model)
id: 019e617dec817d3e9d297ed2cb34d123
description: "Open items: multi-Agent dispatch lives in URN tools (legacy access-control.ts uses primary Agent); directory-aware App identity deferred (spec 026 US2 + US3); cross-reconnect h-set-active-app persistence stubbed; Phase 2b retrofit not landed; memory deletion UI not shipped. (Private-class creation shipped via spec 034 — see follow-ups for the remaining cleanup.)"
tags:
  - spec
  - p3
data:
  version: 0.0.1
nodes:
  - id: 019e61808a5c7ea8b7072a1754650517
    loc: cor:dmo
    rel: "p3: open items in auth/data-model (multi-Agent dispatch, directory-aware App ID, private-class creation, Phase 2b retrofit, memory deletion UI)"
---

## Known gaps

- Multi-Agent dispatch (spec 023 US1) lives in URN-input tool bodies; the legacy `access-control.ts`
  still consults the primary Agent for non-URN paths.
- Directory-aware App identity (spec 026 US2 — `params.capabilities.experimental.hadron.appUrn`
  reader) and mid-session revocation cascade (spec 026 US3) are deferred.
- Cross-reconnect persistence of `h-set-active-app` selection (`UserApiKey.lastActiveAppId`) is
  tracked at `STUBBED-mcp-session-persistence` in `hadron-concept/design-discussions/`.
- **`private`/`personal` are now user-creatable + owner-only via `createMemory`** (spec 034,
  hadron-server #242 — superseded the spec-030 Draft plan). Remaining deferred follow-ups
  (see [[dev::handoffs:2026-06-07-spec-034]]): drop `MemoryVisibility.PERSONAL`/`PRIVATE` + remove
  `Memory.type`; truly org-less memories (`organizationId` still NOT NULL); honor `MemoryShare`
  grantees on the GraphQL read surfaces; encryption-at-rest implementation; portal create-private UI.
- The Phase 2b retrofit that routes `canReadMemory` / `canWriteToMemory` through
  `resolveMemoryAuthorization` (rather than the legacy gate in `access-control.ts`) has not landed;
  two paths are live and must stay consistent.
- TODO: explicit memory deletion / cascade UI per spec 013 is not shipped.

