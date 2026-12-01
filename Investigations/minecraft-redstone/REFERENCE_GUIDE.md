# Minecraft Redstone — investigation reference guide

Start with [the research landscape](../../Research.md). The investigation and glossary follow the existing [Kami Library PTX structure](https://github.com/JadanPoll/FKEN.Kami_Library/tree/main/Investigations/nvidia-ptx). Questions are ordinary nodes with stable IDs and parent_id; applied challenges are ordinary questions too. No custom viewer, new navigation type or duplicate Markdown question tree.

## Scope and evidence

The initial tree prioritizes Java Edition mechanics, because quasi-connectivity and short-pulse piston behavior are edition-dependent. Exact version, experimental flags and server implementation must be recorded for each actual experiment. The Mojang snapshot is historical evidence of an experiment, not proof of present defaults.

All references are marked directional: relevant public search excerpts were consulted for mechanics, comparator, transmission, memory, block updates, observers, pistons, flyers, hopper sorting, crafter, Redpiler, MCHPRS, CraftGPT, the Minecraft-in-Minecraft demonstration, PERSHING, SciCrafter and the evolutionary flying-machine paper. Other linked sources are retrieval directions from the research survey, not inspected implementations. Direct access to full Minecraft Wiki pages was blocked. No in-game tests, complete source-code audit, formal proof or performance benchmark was run. The answers are initial explanatory models and experiment proposals, not certificates.

## Authoring

Apply [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Reject generic engineering questions with superficial Minecraft wording, predictable answers, and curiosities without a worthwhile phenomenon or natural challenge. The initial branches are a generating set, not an obligation to fill every possible topic. Extend from encountered phenomena and actual demonstrations. Prefer attaching reproducible artifacts and measurements to existing questions over adding a second navigation hierarchy.

Use investigation.json for questions, explanations and source references; glossary.json for technical terms and recoverable relationships. Preserve existing IDs on revision. Applied challenges are not yet executed; add exact world/version, initial configuration, observations and source paths when performed.
