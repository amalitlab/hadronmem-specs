---
name: Add Spec
id: 019e615ba99275dbb739beeeec262756
description: "Skill: procedure for adding a new spec node to the platform-specs memory — scan for dups, verify cited identifiers and code paths, locate, add, wire descriptive parent + sibling edges, verify discoverability and parent view."
tags:
  - task
data:
  version: 0.0.1
---

# Skill: Add a spec node to platform-specs memory

**When to invoke.** The user asks to add, document, or codify a new
spec — typically a single rule or a self-contained chunk that belongs
in the law corpus. Not for: design discussions (stay as files),
spec-kit per-feature specs (stay in spec-kits repo), or transient
notes.

**Target memory.** `hadronmemory.com::platform-specs`

## Steps

### 1. Scan for duplicates

- `h-find-nodes` with `tags: ["spec"]` (via query) and the new spec's
  key terms. Try multiple synonyms — the index doesn't stem or fuzz.
- If a substantive overlap is found, stop and ask the user: merge,
  supersede, or proceed as a separate spec? Report match `loc`s and
  a one-line summary of what each says.

### 2. Verify cited identifiers and code paths

Before encoding anything claim-shaped into the corpus, verify it:

- **Cited identifiers** (FR codes, spec IDs, ticket numbers, decision-
  log IDs): grep / search the spec-kits and the codebase to confirm
  the identifier exists AND that its content matches the claim the
  user is making about it. Misattributed identifiers in the corpus
  are worse than no identifier — they propagate as authoritative
  references and rot the spec the moment a reader follows them.
  - If the identifier is a codebase idiom with no spec source (e.g.
    "FR-016" survived as a comment label but no spec's literal FR-016
    actually defines the rule), surface that to the user and decide
    together: drop the identifier from the loc/name, keep it with an
    explicit caveat in the body, or pause to author a real spec FR.
- **Code paths and external URLs** cited in the planned body content:
  confirm they still exist (`ls` for files, `grep` for symbols, web
  fetch for external URLs). Rot-on-day-one citations are the kind of
  bug that erodes trust in the whole corpus.

Carry the verified-or-revised facts into the next step.

### 3. Locate

- Propose a `loc`. `loc` is semantic (group by topic), not by source.
- Read the parent path's existing siblings via `h-list-nodes` to fit
  in cleanly.
- If the parent path doesn't yet exist as a node, surface that — the
  user decides: create the parent first (recurse into this skill on
  the parent), or accept that the new node sits without a parent
  edge.
- Confirm BOTH `loc` AND the intended edge plan (parent edge label,
  sibling edges to wire) with the user before creating. Edge wiring
  is part of locate, not an afterthought.

### 4. Add the spec node

`h-add-node`:
- `urn`: `hadronmemory.com::platform-specs::<loc>`
- `name`: short human-readable name
- `content`: the spec body (Markdown)
- `tags`: `["spec", "p<N>"]` where `N`:
  - `0` — always read (navigation/doc-root)
  - `1` — read on relevance
  - `2` — read when referenced
  - `3` — read rarely
- `data`: `{ "version": "0.0.1" }`
- `nodeType`: omit (default `info`)
- `edges`: OPTIONAL — h-add-node accepts an inline `edges` array, so
  the parent edge and sibling edges from steps 5 and 6 can be wired
  in the same call. The alternative — separate `h-add-edge` calls
  afterward — gives finer control (and clearer per-edge audit
  history) when the edge set isn't fully known at create time. Pick
  whichever fits the situation; both are idempotent.

Record the returned URN.

### 5. Add the descriptive parent edge

**Structural placement is implicit via URN hierarchy** — a node at
`access-control:strict-ownership` is already structurally under
`access-control` for the purposes of `h-list-nodes` traversal. No
"set the parent" call is needed (and no MCP tool does that today —
`h-add-parent-node` *creates* a new parent section node, it does not
attach an existing node to a parent).

What still needs explicit creation is the **descriptive edge** that
gives the parent its ToC entry for this child.

- `h-add-edge`:
  - `sourceUrn`: new spec node's URN (child / higher-PN side)
  - `targetUrn`: parent URN (lower-PN side)
  - `label`: starts with the P-level, then a **summary of what this
    child is about** — written so a reader at the parent level can
    decide whether to traverse without reading the child first.
    Example: `"p1: how chat session lifecycle differs from MCP
    session"`.

The edge lives on the child by design: parents stay uncluttered as
the corpus grows, and the label travels with the node it describes.
When a reader is at the parent, the new edge appears in the parent's
"Referenced by" section as the parent's ToC entry for this child.

Skip if the spec is root-level (no parent exists yet).

### 6. Scan siblings for cross-reference edges

After the parent edge is wired, look at the new node's siblings
(other children of the same parent):

- `h-list-nodes` on the parent's loc (one level deep) to enumerate
  siblings.
- For each sibling, decide whether the new spec has a substantive
  relationship: "depends on," "supersedes," "contrasts with,"
  "elaborates on," etc.
- For each substantive relationship, `h-add-edge`:
  - `sourceUrn`: new spec's URN (still on the child side, per the
    parent-uncluttered principle)
  - `targetUrn`: sibling URN
  - `label`: starts with the P-level, then **names the relationship**
    (not the sibling). Sibling-edge labels read as "this node X's
    relationship to that one"; parent-edge labels (step 5) read as
    "this node X is about". Example:
    `"p1: supersedes the older auth-mcp-tools split"`.

Be conservative — don't manufacture edges to make the graph look
fuller. Three relevant edges is plenty; ten lukewarm ones are noise.
If no sibling has a substantive relationship, skip.

Edges to nodes outside this parent's subtree (broader cross-
references) are out of scope here — they belong to the dedicated
edge-curation pass triggered separately.

### 7. Verify discoverability

- `h-find-nodes` with a query a future AI would plausibly use to
  surface this spec — both the topic phrasing and any identifier the
  spec is known by.
- Confirm the new node appears. If not, the `name` / `description` /
  `content` / `tags` aren't pulling weight — revise.

### 8. Verify the parent view

- `h-read-node` on the **parent** (not just `h-list-nodes`, which
  only shows structural placement).
- Confirm the new node appears in the parent's "Referenced by"
  section with a label that makes sense out of context. A reader at
  the parent level should be able to decide whether to traverse
  without reading the child first.
- If the edge label is uninformative on its own, revise it
  (re-add via `h-add-edge` — the helper is idempotent on
  (source, target, label), so updating the label means deleting the
  old edge first; alternatively, use `h-update-node` to replace the
  full edge set).

## What this skill doesn't do

- Doesn't add **broad** cross-reference edges (to nodes outside the
  parent's subtree). That's a separate corpus-wide edge-curation
  pass, deliberately deferred to its own skill / pass.
- Doesn't create the parent if it's missing. Surface the gap; let
  the user decide whether to recurse.
- Doesn't bump version numbers on updates. New nodes always start
  at `0.0.1` here; bumping is a separate "update spec" operation.
