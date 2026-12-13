---
name: "Finding: specs-engineer briefing points at a missing create-platform-spec task"
id: 01a1cfe00a917043ae54534c3ddf5adc
---

# Finding: the specs-engineer briefing points at a task node that does not exist

**Observed 2026-11-12 (Victor):** the specs-engineer boot prompt says the design-discussion procedure is "step 1 of `hrn:node:hadronmemory.com:specs:tasks:create-platform-spec`". That node does not exist (`node get` returns not found). The procedure now lives in `hrn:node:hadronmemory.com:specs-engineer-system:authoring:common:general-instructions`, step 11 ("Respect the design discussions"), and in the typed author tasks (`authoring:rule:author`, `authoring:feature:author`, `authoring:lifecycle:author`).

**What to do:** follow general-instructions step 11 until the boot prompt is corrected. The boot prompt is compiled for the worker, so the specs engineer doesn't edit it alone. Correcting it is Holger's call (or the boot prompt's owner's).

