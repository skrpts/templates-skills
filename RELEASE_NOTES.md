# Release Notes

## v1.0.6
GH#1388 — declare this package a library rather than a template. The five skills it ships are finished and executable, so the template declaration asserted something untrue of them; no workflow here invokes them, which is what a library is. The replacement is also the graded one: the scan refuses a library declaration when the package runs its own nodes or ships none for anyone else to run, where the flag it replaces could not be wrong. Declaration only: no node, body or behaviour change.

## v1.0.5
GH#1388 item 2 — retype five nodes from `skill` to `document`. `skill-data-analyser`, `skill-email-drafter`, `skill-meeting-summariser`, `skill-quality-reviewer` and `skill-seo-optimiser` are prose descriptions of a capability — Capability / When to Use / What It Does / Inputs / Outputs — with no instruction addressed to a model, so they were reference material typed and served as runnable skills. They move to `documents/` and declare `type: document`, which is what the catalogue already uses for marker-free prose guides. Content unchanged; no node added or removed, and the package still ships ten.

## v1.0.4
GH#1388 item 1 — declare the six inputs the five working skills reference. These five nodes are complete, executable skills whose `{{input.X}}` references carried no `inputs:` block, so the engine had six undeclared inputs across them (7 occurrences, 6 names — `topic` is referenced by two nodes). Declarations only: no body, behaviour or node change.

## v1.0.3
GH#837 — align source `manifest.id` to the catalogue-registered id `e9425981…` (K-037 Option A: catalogue authoritative). The old source id was referenced nowhere but this manifest.

