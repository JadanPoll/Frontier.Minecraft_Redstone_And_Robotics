# Minecraft Redstone — research landscape

Initial research survey, 2026-12-01. Links and descriptions are carried over from the preceding research survey; this is a discovery index, not an independently reproduced or benchmarked collection. Edition/version compatibility and individual claims should be checked when pursuing each source.

## 1. Academic research directly involving Redstone

| Research | Year | What it investigates |
|---|---:|---|
| [PERSHING](https://sigtbd.csail.mit.edu/pubs/2016/paper4.pdf) | 2016 | Automatic placement and routing of Redstone circuits from hardware descriptions. |
| [Incremental Improvements on Placement and Routing](https://sigtbd.csail.mit.edu/pubs/2018/sigtbd18-paper-3.pdf) | 2018 | Improving automated Redstone physical design. |
| [EvoCraft: A New Challenge for Open-Endedness](https://arxiv.org/abs/2012.04751) | 2020 | Evolving structures and autonomous machines in Minecraft. |
| [Evolving Flying Machines Using Quality Diversity](https://arxiv.org/abs/2302.00782) | 2023 | Discovering functional mechanical machines through evolutionary algorithms. |
| [Automated Configuration of Redstone Circuits Using a Multimodal Model](https://eurekamag.com/research/103/632/103632953.php) | 2025 | AI agents constructing logical circuits. |
| [Digital Twin for Designing Logic Gates](https://www.mdpi.com/2079-9292/15/3/499) | 2026 | Automated circuit verification, synchronization and simulation. |
| [SciCrafter](https://arxiv.org/abs/2604.24697) | 2026 | Experimental causal discovery and engineering by AI agents. |

[SciCrafter project and demonstrations](https://scicrafter-bench.github.io/). Especially relevant to RSM/REM: knowledge-gap identification, experimental discovery, consolidation and application. The preceding survey reported roughly 26% success for frontier models under the benchmark scaffold; consult the paper for the precise aggregation and conditions.

## 2. Existing engineering achievements

| Project | Achievement | Sources |
|---|---|---|
| CHUNGUS 2 | A 1 Hz Redstone processor demonstrating computer architecture under spatial and timing constraints. | [Demonstration](https://www.youtube.com/watch?v=FDiapbD0Xfg) |
| Minecraft inside Minecraft | Programmable Redstone computer and graphics processor running a miniature 3D Minecraft implementation. | [Source](https://github.com/sammyuri/minecraft), [demonstration](https://www.youtube.com/watch?v=-BP7DhHTU-I) |
| CraftGPT | Roughly five-million-parameter language model implemented using Redstone mechanics; accelerated simulation makes inference more practical. | [Source](https://github.com/sammyuri/craftgpt), [demonstration](https://www.youtube.com/watch?v=VaeI9YgE1o8) |
| Evolutionarily discovered flying machines | Evolutionary search discovers functional piston and block arrangements instead of explicitly designing them. | [Research group and implementations](https://people.southwestern.edu/~schrum2/SCOPE/minecraft.php) |

## 3. Existing engineering infrastructure

| Repository | Constituent capability |
|---|---|
| [PERSHING](https://github.com/qmn/pershing) | Automatic physical circuit design |
| [Dewey](https://github.com/qmn/dewey) | C implementation of placement and routing |
| [MinecraftHDL](https://github.com/itsfrank/minecrafthdl) | Verilog-to-Redstone synthesis |
| [Redstone Compiler](https://github.com/Redstone-Compiler/redstone-compiler) | HDL synthesis, clustering, routing and timing |
| [RedstoneTranslator](https://github.com/MineRealms/RedstoneTranslator) | CAD pipeline with electrical rule checking |
| [RTL2MC](https://github.com/NTP17/rtl2mc) | SystemVerilog compilation and in-game testing |
| [MCHPRS](https://github.com/MCHPR/MCHPRS) | High-performance multithreaded Minecraft server |
| [Redpiler](https://github.com/MCHPR/MCHPRS/blob/master/docs/Redpiler.md) | Compilation of physical Redstone into executable dependency graphs |
| [Redstone Verify](https://github.com/formalized-si/redstone-verify) | SAT, Lean 4 and formal equivalence verification |
| [Alternate Current](https://github.com/SpaceWalkerRS/alternate-current) | Efficient Redstone update algorithms |
| [Redstone Agent](https://github.com/Ariza-Sun/minecraft-redstone-agent) | Natural language to constructed and tested circuits |
| [Computational Redstone](https://github.com/Rektoooooo/computational-redstone) | Agent knowledge library and circuit schematics |

Redpiler is particularly interesting as the reverse direction of hardware synthesis: extracting a computational dependency graph from a physical circuit and optimizing execution. This opens up decompilation, intermediate representations, recognition and equivalence checking.

## 4. Wider research possibility landscape

These are survey directions, not yet calibrated question-tree entries.

| Research domain | Generative research question |
|---|---|
| Computational foundations | What is the smallest generating set of blocks necessary for universal computation? |
| Computer architecture | What processor architectures are optimal under Minecraft's physical laws rather than silicon's? |
| Physical design | Can software discover circuits more compact and faster than expert-designed circuits? |
| Asynchronous computation | Can circuits eliminate global clocks and coordinate through local events? |
| Formal methods | Can every generated machine carry a machine-checkable correctness certificate? |
| Reverse engineering | Can arbitrary Redstone structures be lifted into higher-level functional representations? |
| Mechanical engineering | Can pistons, observers and movable blocks implement general-purpose robotics? |
| Industrial engineering | Can autonomous factories optimize production, transportation, storage and resource allocation? |
| Artificial life | Can machines reproduce, adapt, repair themselves or construct more sophisticated machines? |
| AI scientific discovery | Can an agent independently rediscover Minecraft's physical laws through experimentation? |
| AI engineering | Can an agent progress from functional intent to a verified, operational physical machine? |
| Simulation engineering | How much of Minecraft's computational behavior can be preserved while eliminating its unnecessary simulation overhead? |

Distinguish implementing known computation in Redstone from discovering computation uniquely suited to Redstone (movable memory, 0–15 signal strengths, spatial connectivity and mechanical state).

## 5. Communities and knowledge ecosystems

| Resource | Why investigate it |
|---|---|
| [Open Redstone Engineers](https://discourse.openredstone.org/) | Computational Redstone specialists and architectural knowledge |
| [ORE GitHub](https://github.com/OpenRedstoneEngineers) | Community-developed software |
| [MattBatWings](https://www.youtube.com/@mattbatwings) | Computational Redstone engineering and instruction |
| [Sammyuri](https://github.com/sammyuri) | Frontier computational achievements |
| [Minecraft Storage Catalog](https://storagecatalog.org/) | Industrial logistics, documented designs and specialized terminology |
| [r/technicalminecraft](https://www.reddit.com/r/technicalminecraft/) | Broader technical engineering community |
| [Minecraft Wiki: Redstone Mechanics](https://minecraft.wiki/w/Redstone_mechanics) | Substrate behavior and empirical knowledge |
| [Redstone University](https://redstone.university/) | Computer architecture taught through construction |
| [Redstone Studio](https://redstonestudio.org/) | Browser-based experimentation |

Practitioner knowledge is a first-class source alongside academic literature. Treat Java Edition and Bedrock Edition as distinct experimental substrates where their mechanics differ.
