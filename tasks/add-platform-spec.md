---
name: Add a platform-spec (implementation-agnostic)
id: 019eacd5e4ca756db2b66a72e16ea946
type: task
description: "End-to-end guide for adding a durable, implementation-agnostic spec node to the hadron platform-specs corpus (organized by conceptual domain): the litmus test for what belongs, the URN layout, the node-shape rubric, the anti-patterns that rot a spec, and the full mechanical procedure (scan dups → verify cited identifiers → locate → add → wire descriptive child-edges → verify discoverability + parent view)."
abstract: "End-to-end guide for adding a durable, implementation-agnostic spec node to the hadron platform-specs corpus (urn:memory:hadronmemory.com::platform-specs) — the cross-repo law corpus that must stay true across hadron-server, hadron-portal, and hadron-docs rewrites. Covers both halves: WHAT belongs + how to write it (the litmus test, the domain-organized URN layout of auth / access-control / api-surface / data-model / urn-scheme, the node rubric of definition → rule+invariants+examples → durable-vs-tunable → mandatory what-invalidates → subordinate where-enforced, P-level tagging, and the anti-patterns that rot a spec) AND the mechanical procedure to add it (scan for duplicates, verify cited identifiers and code paths, locate, h-add-node, wire the descriptive child-edge — structural placement is implicit via URN hierarchy — scan siblings for cross-refs, and verify discoverability + the parent view). Absorbs the former tasks:add-spec procedure."
abstractOriginHash: 99ab44a9
tags:
  - meta
  - conventions
  - contributing
  - authoring
  - platform-specs
  - task
seq: 2
data:
  version: 0.0.1
properties:
  claudeSkill:
    name: add-hadron-platform-spec
    description: How to capture a durable platform contract as an implementation-agnostic spec node in the hadron platform-specs Hadron memory (urn:memory:hadronmemory.com::platform-specs) — the cross-repo law corpus spanning hadron-server, hadron-portal, and hadron-docs. Use when a change introduces or modifies a platform-level contract a reader in another repo relies on — a schema invariant or CHECK constraint, an access/visibility rule, a GraphQL/MCP surface's auth or defaults, an enum's members, a lifecycle/tenancy/URN-grammar rule — or when extracting durable contracts out of Spec Kit (hadron-server/specs/NNN-*) working docs. Covers the litmus test for what belongs, the domain-organized URN layout (auth / access-control / api-surface / data-model / urn-scheme), the required node shape (definition, rule with invariants and examples, durable-vs-tunable split, mandatory what-invalidates, subordinate where-enforced), P-level tagging, the anti-patterns that rot a spec, and how it pairs with tasks:add-spec for the mechanical add and edge-wiring.
nodes:
  - id: 019e6a52f45a7379b81c4edc1bc18064
    loc: cor:acl:010:02
    rel: "gold-standard example: a crisp rule + where-enforced + what-bypasses/what-doesn't"
  - id: 019e617deb7e745a9304d0e7ed156ede
    loc: cor:acl:010:01
    rel: "gold-standard example: per-class read/write rules with the CHECK invariants spelled out"
  - id: 019e61808c4670e6b1d537579cb4edef
    loc: cor:dmo:060:01
    rel: "gold-standard example: entity shape + invariants + class semantics"
---

# Add an implementation-agnostic spec to platform-specs

`urn:memory:hadronmemory.com::platform-specs` is the **cross-repo law corpus** —
the durable record of what the Hadron platform *means*: schema invariants,
access-control rules, the API contract, URN grammar. It is the source of truth
that must survive implementation rewrites across `hadron-server`,
`hadron-portal`, and `hadron-docs`. The code in any one repo is the
*implementation*; this corpus is the *contract*. This task is the end-to-end
guide — **what** belongs and how to write it (the rubric), then **how** to add it
(the procedure).

Gold-standard nodes to imitate:
[access-control:strict-ownership](urn:node:hadronmemory.com::platform-specs::access-control:strict-ownership)
(a crisp rule + where-enforced + what-bypasses/what-doesn't),
[access-control:memory](urn:node:hadronmemory.com::platform-specs::access-control:memory)
(per-class rules with the CHECK invariants spelled out),
[data-model:entities:memory](urn:node:hadronmemory.com::platform-specs::data-model:entities:memory)
(entity shape + invariants + class semantics).

---

# Part 1 — What belongs, and how to write it

## Disposable working doc ≠ durable spec

Spec Kit's `hadron-server/specs/NNN-*/` folder (`spec.md`, `plan.md`, `tasks.md`,
FR-numbered requirements) is a **build artifact**. It lives and dies with the
branch and is free to name files, columns, env vars, and migration steps. **Do
not treat it as the spec.** Your job here is to extract the *durable contract* it
implements into a platform-specs node, written so it stays true after the
migration lands and the code moves. Two artifacts, two lifespans — when the
feature ships, the spec-kit `spec.md` gets marked implemented and the durable
rule lives here. (Link back to that spec-kit folder from the spec's Provenance
footer — §6 — not from its rule.)

## Does it belong here? (the litmus test)

Write a spec node when a change introduces or modifies a **platform-level
contract** that another repo or a future engineer relies on:

- a **schema invariant** — a CHECK constraint, a nullability rule, a
  `class ⇔ column` biconditional (`class IN ('personal','private') ⇔ userId IS NOT NULL`);
- an **access / visibility rule** — who can read/write a class, what bypasses and
  what explicitly does not;
- the **shape of a callable surface** — a GraphQL query/mutation's auth and
  defaults, an MCP tool's scoping, a deprecation;
- an **enum's meaning and members**, or a **lifecycle / eligibility / delivery
  contract** (states, transitions, who-decides-vs-who-delivers);
- a **URN-grammar or tenancy invariant**.

**The test:** *would an agent or engineer working in another Hadron repo need to
read this to know what the platform guarantees — independent of how any one repo
implements it?* If yes → spec. **Not for:** design discussions (stay as files /
`dev::` notes), the per-feature spec-kit requirements (stay in the spec-kit
folder), or transient implementation notes (a `dev::` finding / handoff). If the
only audience is whoever is wiring up this specific change in this repo, it isn't
corpus law.

## Where it goes — URN layout (organized by domain, not by service)

Unlike a service-segregated backend, the hadron corpus is sliced by **conceptual
domain**, mirroring the platform's architecture:

```
urn:node:hadronmemory.com::platform-specs::<domain>[:<sub>]:<concept>
                                            └ domain   └ optional  └ kebab-case rule
```

The live domains:

- **`auth`** — authentication, token formats, sessions, sign-in flows, principal
  terminology.
- **`access-control`** — per-class read/write rules, strict ownership,
  app-scoping, advisory-vs-strict tools.
- **`api-surface`** — the callable contract: `graphql`, `mcp`, auth entry points.
- **`data-model`** — schema: `entities:<model>` (one node per Prisma model),
  multi-tenancy invariants, tenancy/scoping, soft-delete, cascade-summary.
- **`urn-scheme`** — URN grammar + safety invariants.
- plus narrower roots like `chats` and `git-sync`.

Pick the domain the way the architecture is sliced: an ownership/visibility rule →
`access-control`; a new column or CHECK → `data-model:entities:<model>`; a query's
auth/defaults → `api-surface:graphql`; a token/session rule → `auth`. A single
contract often touches two domains (a CHECK *and* an access rule) — put the
**authoritative** statement in its home domain and **cross-edge** the other,
rather than copying it. Duplication is how two nodes drift out of sync — the exact
staleness this corpus fights.

Concept slug is kebab-case and names the **rule**, not the ticket or the spec
number (`strict-ownership`, not `spec-035`).

> **Addressing direction (under consideration — not yet adopted here).** The
> micromentor `platform-specs` corpus is piloting **loc-as-citation**: the loc
> *is* a stable, legal-code-style number (`service:feature:rule:flow`, e.g.
> `msg:010:02:03`) so a citation resolves directly via `h-read-node` and RAG over
> the abstract handles discovery. This hadron corpus currently uses the
> **readable, domain-organized locs above** — adopting numbered locs here is a
> separate decision plus a corpus migration, not yet made. Until that call,
> readable locs stand; everything else in this task (rubric, the abstract-as-
> retrieval-surface rule, P-levels, procedure, provenance footer) applies either
> way.
>
> *If adopted here, the top-level `SSS` slot maps to a **domain code** — hadron is
> domain-organized, not service-organized, so the domain plays the role
> micromentor's service plays: `aut` (auth), `acl` (access-control), `api`
> (api-surface), `dmo` (data-model), `urn` (urn-scheme), `cht` (chats), `git`
> (git-sync). Same frozen-3-letter discipline; existing sub-areas like
> `data-model:entities` would become the feature/rule levels.*

## The node shape (the rubric — every section earns its place)

Front-load the contract; a reader should get it from the first two lines. Then:

1. **One-line definition / what it governs** — plain language, no jargon.
2. **The rule, with invariants and concrete examples.** Spell out *what holds* and
   *what doesn't* — the CHECK biconditional, the enum value that's now forbidden,
   the bypass that does NOT apply. Examples and edge cases are what make a contract
   unambiguous (the strict-ownership node's "what does NOT bypass" list is the
   model).
3. **Durable-vs-tunable split — state it explicitly.** Separate the *contract*
   (durable: the enum members, the biconditional, the ordering) from the *dials*
   (tunable: a default value, a TTL, a batch size). A reader must know which lines
   are load-bearing and which are knobs.
4. **"What invalidates this spec" — mandatory.** Name the changes that would make
   it wrong: dropping/adding an enum value, re-keying a CHECK, moving an auth gate,
   changing a default. This is the section that makes the node *maintainable* — it
   tells a future PR author whether their change must touch this node, and it is
   what a staleness audit keys on. A spec without it rots silently. (The corpus
   already emits an abstract-staleness signal when body and abstract drift;
   section 4 is the human-readable counterpart.)
5. **(Subordinate) "Where it's enforced / where it lives in code."** The hadron
   corpus *does* carry short code pointers (the `resolveMemoryAuthorization.ts` /
   CHECK-constraint-name references) — but keep them clearly labeled as volatile
   implementation, never load-bearing for the rule, and prefer a **count of
   sync-sites + the constraint/symbol name** over line numbers. Omit rather than
   guess.
6. **(Optional) "Provenance & links" — a footer, not the rule.** A clearly
   separated section at the foot of the body, with **only the links that exist**:
   - **Spec Kit** — the `hadron-server/specs/NNN-*/` spec this was extracted from
     (folder name + FR refs; prefer the folder / a GitHub permalink over line
     numbers).
   - **Issue** — the GitHub issue (or Asana task) where it was requested / discussed.
   - **PR** — the GitHub PR that shipped it.
   - **Public docs** — the `hadron-docs` (MkDocs) page documenting this rule
     publicly.

   These are **provenance**, not the contract — keep them in this footer, never
   woven into sections 1–4 (that is exactly what the FR-list / decision-log /
   file-path anti-patterns forbid *in the rule*). They are volatile by nature, and
   that's fine here: a dead provenance link is a cheap fix in a clearly-optional
   footer, whereas a dead reference inside the rule is a lie. Omit any that don't
   exist.

Also set the **`abstract`** field (paragraph-length) — it is the read-preview, the
staleness anchor, **and the vector-search (RAG) retrieval surface**: the memory's
vector index embeds it, so for a reader searching by *meaning* the abstract is how
your spec gets found. Make it a self-contained statement of the contract written
for semantic search, not a teaser — and keep it in sync with the body. A drifted
abstract trips the spec-032 `abstract-stale` signal, which with RAG means readers
*find* a spec that no longer matches what it says.

## Anti-patterns (do none of these)

- ❌ **Build-step requirements.** "FR-007: backfill
  `class='system' WHERE type='AGENT_SYSTEM'`" is a migration step, not a contract.
  State the *invariant* it establishes ("`type` is gone — branch on `class`;
  `class='system'` is the agent's own definition").
- ❌ **FR-numbered MUST lists** that mirror the build steps, not the platform.
  Write prose a reader follows, not a checklist a coder ticks. *(A **link** to the
  originating FR/PR/issue is fine — in the Provenance footer, §6, never woven into
  the rule.)*
- ❌ **Decision logs / "Approved correction" audit trails** — valuable on the
  branch, noise in the corpus.
- ❌ **Line numbers and "currently / today."** Code pointers are allowed (§5) but
  must be subordinate and volatile-labeled; line numbers and temporal words rot on
  the next PR.
- ❌ **Unverified citations.** Never encode an FR code, spec ID, decision-log ID,
  or code path you haven't confirmed exists *and says what you claim* (see
  Procedure step 2). A misattributed identifier propagates as authoritative and
  rots the moment a reader follows it — the single highest-trust-cost mistake in
  the corpus.
- ❌ **Duplicating a rule across two domains** instead of stating it once and
  cross-edging. Two copies drift.
- ❌ **No invalidation criteria** (§4 missing) — nobody can then tell when to
  update it.
- ❌ **No abstract, or a stale one.** The abstract is the vector-search retrieval
  surface — a spec without one is hard to find by meaning, and one whose abstract
  has drifted from its body (`abstract-stale`) is *found wrong*. Keep it fresh.
- ❌ **Written for generation, not reading.** Template-complete but audience-less.
  If no human/agent reader is the intended audience, it isn't a spec.

---

# Part 2 — Procedure (how to add it)

### 1. Scan for duplicates

- `h-find-nodes` with `tags: ["spec"]` plus the new spec's key terms. Try multiple
  **synonyms** — keyword mode is substring-only; it doesn't stem or fuzz, and body
  text isn't indexed. A **`mode:vector`** query (semantic) is the complement — it
  finds a near-duplicate phrased differently.
- If a substantive overlap turns up, **stop and ask** the user: merge, supersede,
  or proceed as a separate spec? Report the matching `loc`s and a one-line summary
  of each.

### 2. Verify cited identifiers and code paths

Before encoding anything claim-shaped, verify it:

- **Cited identifiers** (FR codes, spec IDs, ticket / decision-log numbers): grep
  the spec-kits and codebase to confirm the identifier exists *and* that its
  content matches the claim you're making about it. Misattributed identifiers are
  worse than none — they read as authoritative and rot on the first follow.
  - If the identifier is a codebase idiom with **no real spec source** (e.g.
    "FR-016" survives as a comment label but no spec's literal FR-016 defines the
    rule), surface that and decide with the user: drop it from the loc/name, keep
    it with an explicit caveat in the body, or pause to author a real spec FR.
- **Code paths and external URLs** (including Provenance-footer links): confirm
  they still exist (`ls` for files, `grep` for symbols, fetch for URLs). Rot-on-day-
  one citations erode trust in the whole corpus. Carry the verified-or-revised
  facts forward.

### 3. Locate

- Propose a `loc` in the right domain (Part 1 → URN layout). `loc` is semantic
  (group by topic), not by source branch.
- `h-list-nodes` the parent path to read existing siblings and fit in cleanly.
- If the parent path doesn't exist yet as a node, **surface it** — the user
  decides: create the parent first (a short `info` section node, then a descriptive
  edge to its domain root), or accept that the new node sits without a parent edge.
  Note: no MCP tool "attaches" an existing node to a parent — structural placement
  is implicit via the URN hierarchy (step 5), and `h-add-parent-node` *creates* a
  new section node, it does not re-parent an existing one.
- Confirm **both** the `loc` and the intended **edge plan** (parent-edge label,
  sibling edges to wire) with the user before creating. Edge wiring is part of
  locating, not an afterthought.

### 4. Add the node

`h-add-node`:

- `urn`: `hadronmemory.com::platform-specs::<loc>`
- `name`: short human-readable name
- `content`: the spec body (the Part 1 rubric, including the optional Provenance
  footer)
- `abstract`: the paragraph-length read-preview, staleness anchor, **and
  vector-search retrieval surface** — write it for semantic search and keep it in
  sync with the body (it's how the spec is found by meaning)
- `tags`: `["spec", "p<N>"]`, where the **P-level** sets read-priority:
  - `p0` — always read (navigation / doc-root)
  - `p1` — read on relevance
  - `p2` — read when referenced
  - `p3` — read rarely
- `data`: `{ "version": "0.0.1" }`
- `nodeType`: omit (defaults to `info`)
- `edges`: optional — `h-add-node` accepts an inline `edges` array, so the parent
  and sibling edges (step 5) can be wired in the same call. Separate `h-add-edge`
  calls afterward give finer per-edge audit history when the set isn't fully known
  at create time. Both are idempotent; pick whichever fits.

Record the returned URN.

### 5. Wire edges

**Structural placement is implicit via the URN hierarchy** — a node at
`access-control:strict-ownership` is already under `access-control` for
`h-list-nodes` traversal. What still needs explicit creation is the **descriptive
edge** that gives the parent its table-of-contents entry for the child.

- **Parent edge** — `h-add-edge` with `sourceUrn` = the new node (the child),
  `targetUrn` = the parent, `label` = `p<N>:` + **a summary of what this child is
  about**, written so a reader at the parent can decide whether to traverse without
  opening the child. The edge lives on the *child* by design: parents stay
  uncluttered as the corpus grows, and the label travels with the node it
  describes. It surfaces in the parent's *Referenced by* section. (Skip if the
  spec is root-level.)
- **Sibling cross-references** — `h-list-nodes` the parent one level deep; for any
  sibling with a *substantive* relationship (depends-on, supersedes, contrasts-
  with, elaborates), `h-add-edge` from the new node with `label` = `p<N>:` + the
  **relationship** (parent-edge labels read "this node *is about* X"; sibling-edge
  labels read "this node's *relationship to* that one"). Be conservative — three
  relevant edges beat ten lukewarm ones; none is fine.
- **Cross-memory back-reference** — when the spec records something that just
  **shipped**, add a non-destructive `h-add-edge` *from* the implementing
  `dev::findings:*` / `dev::handoffs:*` node *to* the spec, so the finding's
  *Referenced by* surfaces the durable contract it produced.

Broad cross-references to nodes *outside* the parent's subtree are out of scope
here — they belong to a separate corpus-wide edge-curation pass.

### 6. Verify discoverability and the parent view

- **Discoverability** — `h-find-nodes` with a query a future agent would
  plausibly use (both the topic phrasing and any identifier the spec is known by),
  **including a `mode:vector` query** since the abstract is embedded for semantic
  search. If it doesn't surface — or ranks below less-relevant nodes — the `name` /
  `description` / `tags` / `abstract` aren't pulling weight; a missing or stale
  abstract is the usual cause. Revise.
- **Parent view** — `h-read-node` the *parent* (not just `h-list-nodes`, which
  only shows structural placement) and confirm the new node appears in *Referenced
  by* with a label that makes sense out of context. If the label is uninformative
  on its own, revise it (re-add via `h-add-edge`; it's idempotent on
  `(source, target, label)`, so changing the label means deleting the old edge
  first, or replacing the full edge set with `h-update-node`).

---

## What this task does NOT do

- **No broad cross-reference edges** (to nodes outside the parent's subtree) —
  that's a separate corpus-wide edge-curation pass.
- **Doesn't create a missing parent for you** — it surfaces the gap (step 3) and
  lets the user decide.
- **Doesn't bump version numbers on updates** — new nodes start at `0.0.1`;
  bumping is a separate "update spec" operation.

## Conventions recap

- `nodeType: info`; tags `["spec", "p<N>"]`; `data: { "version": "0.0.1" }`. Slugs
  kebab-case, naming the rule. Contract POV throughout.
- One contract per node. A feature spanning several (a CHECK + an access rule + a
  GraphQL default) is either one cohesive node, or a small parent with a child each
  when each is independently referenced.
- **Always carry a fresh, self-contained `abstract`** — it's the RAG retrieval
  surface; keep it in sync with the body.
- **Provenance links live in the §6 footer**, optional, only if they exist; never
  in the rule.
- **Don't restate the schema/code.** Capture the non-obvious *what*, the *why*,
  and the *traps*; cite `schema.prisma` / `typeDefs.ts` as the contract, don't
  transcribe them.
- **Prune.** A stale or wrong spec is worse than none — fix or delete it. This
  corpus is periodically audited for exactly that; keep it clean.
- Don't assert what you don't know. If part of the contract is owned / evaluated
  elsewhere, say so and flag it as a candidate for its own node rather than
  inventing the definition.
