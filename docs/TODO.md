# TODO — Content gaps found during the Zensical migration

This file is excluded from the build (`exclude_docs:` in `mkdocs.yml`), so
it never appears on the live site. It records genuine, pre-existing content
gaps found while migrating this repo to build with Zensical alongside
MkDocs — nothing here was introduced by, or is specific to, that migration.

## Most chapter-embedded MicroSims were never built

Chapters 1–4 (and likely others) embed `<iframe>`s pointing at **40 distinct
MicroSim paths** under `docs/sims/`, but only **4 of those 40** actually
exist on disk:

- `sims/neuron-structure/` (exists)
- `sims/scientific-method/` (exists)
- `sims/signal-transduction-pathway/` (exists)
- `sims/standard-deviation/` (exists)

The following 36 sims are referenced by `<iframe src="../../sims/<id>/...">`
in one or more chapter pages but have no corresponding directory under
`docs/sims/` at all, so every one of those embeds 404s today, under both
MkDocs and Zensical equally (this is not a Zensical-specific regression):

```
action-potential, amnesia-explorer, attachment-styles-simulator,
brain-imaging-methods, brain-regions, circadian-rhythm-visualizer,
confounding-variables, cortex-split-brain, depth-constancy-explorer,
drug-mechanism-simulator, ear-anatomy-infographic, encoding-strategies-lab,
ethics-decision-tree, eye-anatomy-infographic, eyewitness-memory-distortion,
forgetting-curve-simulator, gestalt-explorer, heuristics-scenario-explorer,
hormones-behavior-matcher, intelligence-theories-comparison,
iq-distribution-explorer, memory-type-sorter, mental-representation-explorer,
multi-store-memory-model, nervous-system-organization,
neurotransmitter-explorer, parenting-styles-outcomes, piaget-stages-explorer,
prenatal-development-timeline, problem-solving-obstacles,
retrieval-cues-explorer, serial-position-explorer, sleep-stages-timeline,
subcortical-brain-regions, synaptic-cleft-infographic,
test-reliability-validity-explorer, working-memory-model
```

Not fabricated or fixed as part of this migration — building 36 MicroSims is
real authoring work, out of scope for a build-system migration. Each would
need the `microsim-generator` skill run against its chapter's existing
description of what the sim should show.

## 5 built MicroSim pages were missing from `nav:`

`feedback-loop-simulator`, `neuron-structure`, `scientific-method`,
`signal-transduction-pathway`, and `standard-deviation` all have a real,
built `index.md` + `main.html` under `docs/sims/`, but none were in
`mkdocs.yml`'s `nav:` block (MkDocs reports this as an INFO line, not a
`--strict` failure, so it went unnoticed). Fixed as part of this migration —
added to the `MicroSims` nav section, since this is real, working content a
reader would want to reach, not scratch content.

Likewise `docs/learning-graph/book-metrics.md` and
`docs/learning-graph/chapter-metrics.md` were built, current (cross-check
against the real 16 chapters confirmed they're not stale), and orphaned from
`nav:` — added under `Learning Graph`.

## No `status:` frontmatter on any MicroSim page

None of the 6 real sim pages (`feedback-loop-simulator`, `graph-viewer`,
`neuron-structure`, `scientific-method`, `signal-transduction-pathway`,
`standard-deviation`) have the `status: scaffold|built|approved` frontmatter
field AGENTS/CLAUDE conventions call for, so the colored nav-dot feature
never lights up for any of them. Not set as part of this migration —
picking `built` vs. `approved` is the author's own judgment call, not a
mechanical fix.
