# Minecraft robotics and mechanical engineering — research landscape

Surveyed 2026-12-01. Companion to [Research.md](Research.md), not a duplicate of computational Redstone. The goal is to recover ingenious mechanisms, understand their constituent capabilities, and invent new compositions. Treat vanilla Java, Bedrock, rule-changing mods and physical robotics as distinct substrates. Source descriptions derive from indexed excerpts, abstracts, public project pages and demonstration descriptions; no designs have been rebuilt, no video has been watched end-to-end, and no code has been benchmarked.

## 1. Established mechanical inventions and precedent

| Resource | Contribution |
|---|---|
| [Flying machines](https://minecraft.wiki/w/Tutorial:Flying_machines) | Engines, payloads, extensions, docking and four-way machines |
| [15-block docking machine schematic](https://vjeux.github.io/redstonepedia/circuits/fly/fly-docking-15b-narrow.html) | Downloadable example with repeatable round trip |
| [Flying machine payload schematic](https://vjeux.github.io/redstonepedia/circuits/fly/fly-payload-n1.html) | Example with payload |
| [100x100 flush and seamless door](https://www.youtube.com/watch?v=Dm9a_Eb8MXo) | Historical large expandable door demonstration |
| [Honey Block Heroes](https://www.minecraft.net/en-us/article/honey-block-machines) | Mojang's examples of conveyors and multi-engine lifts |
| [How To Build The Ultimate Quarry In Minecraft](https://www.youtube.com/watch?v=ElJ0tEybX_g) | Engineering integration demonstration |
| [This Should NOT Have Been One Video](https://www.youtube.com/watch?v=u3fCQsDKkqQ) | Catalog of technical constructions; credits in description |
| [Piston circuits](https://minecraft.wiki/w/Redstone_circuits/Piston) | Extenders and control mechanisms |
| [Piston uses](https://minecraft.wiki/w/Tutorial:Piston_uses) | Doors and extenders |
| [Piston mechanics](https://minecraft.wiki/w/Piston) | Indexed rules for movement and adhesion |

Four-way engines demonstrate motion along multiple axes without assuming a rotary joint. Honey/slime separation lets engineers partition moving groups. Large doors and quarries are system-integration case studies rather than merely large circuits. Capture a schematic and recover its movement cycle before generalizing.

## 2. Academic mechanism discovery in Minecraft

| Research | Date | Consequential result |
|---|---:|---|
| [EvoCraft](https://arxiv.org/abs/2012.04751) | 2020 preprint | Programmatic Minecraft laboratory; initial evolutionary baseline failed to evolve autonomous moving machines. |
| [Evolving Flying Machines Using Quality Diversity](https://arxiv.org/abs/2302.00782) | 2023 | Later work evolved flyers using fitness and quality-diversity methods. Investigate encoding and stepping stones, not just the existence of success. |
| [SCOPE Minecraft](https://people.southwestern.edu/~schrum2/SCOPE/minecraft.php) | Ongoing resource | Research implementations, examples and demonstrations. |
| [ITU REAL Lab](https://real.itu.dk/project/open-ended-evolution/) | Research program | Open-ended evolution and Minecraft as a generative research environment. |

## 3. Physical robotics and mechanical engineering analogues

| Resource | Contribution |
|---|---|
| [MIT M-Blocks](https://www.csail.mit.edu/research/m-blocks-modular-robotics) | Self-reconfigurable modular robots |
| [MIT ElectroVoxel](https://hcie.csail.mit.edu/research/Electrovoxel/electrovoxel.html) | Electromagnetic hinging and pivoting |
| [Discrete robotic construction](https://dspace.mit.edu/entities/publication/1cd44178-eaba-4257-ba97-6fdf3642b0d1) | Integrated mechanisms, structure, actuation and circuitry |
| [Recursive Robotic Assemblers](https://dspace.mit.edu/entities/publication/df79f391-6cf5-4f8c-bbd3-409b3fed95b8) | Functional voxels and recursive construction |
| [Hierarchical Discrete Lattice Assembly](https://dspace.mit.edu/entities/publication/48488a95-8553-4ed6-82b2-20fa987eb9e0) | Hierarchical construction and digital twin |
| [Modular Inchworm Lattice Assembler robots](https://sap.mit.edu/news/robotically-assembled-building-blocks-could-make-construction-more-efficient-and-sustainable) | 2026 physical lattice traversal and voxel manipulation |
| [Voxel Invention Kit](https://news.mit.edu/2025/new-platform-lets-anyone-rapidly-prototype-large-sturdy-interactive-structures-0318) | Discrete structural prototyping with FEA |

These are not Minecraft implementations. The real world has inertia, gravity, energy, force limits, compliance, tolerances and structural loads. Minecraft's geometric constraints and tick-based state transitions can still inspire transferable ideas in modular actuation, reconfiguration planning, lattice assembly and design automation. MIT's modular inchworm lattice assembler is especially relevant: alternating gripper anchoring and voxel manipulation compose into a useful construction robot.

## 4. Experimental infrastructure

| Resource | Contribution |
|---|---|
| [Fabric Carpet](https://github.com/gnembon/fabric-carpet) | Tick control and experimental environment |
| [Scarpet blocks and world API](https://github.com/gnembon/fabric-carpet/blob/master/docs/scarpet/api/BlocksAndWorldAccess.md) | Programmatic state inspection and world manipulation |
| [Litematica](https://github.com/maruohon/litematica) | Schematic capture and reproduction |
| [SCOPE Minecraft research](https://people.southwestern.edu/~schrum2/SCOPE/minecraft.php) | Implementations and demonstrations |

Preferred baseline: a pinned vanilla-compatible Java test world, instrumentation with rule-altering features disabled, schematic capture, reproducible reset and tick-level observations. Record edition, version, mod configuration, input, initial block states and observable motion. For an autonomous flyer, measure repeated configuration recurrence up to translation rather than mere center-of-mass change.

## 5. Practitioner communities and archives

| Resource | Contribution |
|---|---|
| [Slimestone Tech Archive](https://discord.gg/njpAkGb5tc) | Community mechanism and schematic archive; invitation indexed, not joined |
| [Technical Minecraft resources index](https://gist.github.com/JoakimThorsen/e90bd7a588af25ae529530987d9acc8a) | Broader community discovery index |
| [Minecraft Storage Catalog](https://storagecatalog.org/) | Logistics archive |

The Slimestone Tech Archive is a high-priority discovery source: find archived mechanisms, schematic downloads, creator credits, version caveats and failures. Its invite appears in the public [technical community list](https://gist.github.com/CommandLeo/1e865f91923c557f2acbb25ac258ce07); membership and individual archive contents have not been verified. Preserve attribution and original artifacts rather than re-uploading other creators' work without permission.

## 6. Modded robotics — separate experimental substrate

| Resource | Contribution |
|---|---|
| [Create mod](https://github.com/Creators-of-Create/Create) | Mechanical bearings, gantries and arms; different substrate |
| [Six-axis Minecraft robot arm](https://github.com/ConnallM/6dof-arm) | Create/Aeronautics/ComputerCraft arm and docking; repository claims |
| [Create Avionics](https://solastrius.github.io/CreateAvionics/) | ComputerCraft interface for ship peripherals |

Create's bearings and gantries, plus programmable control and airship peripherals, open a distinct set of mechanisms. The six-axis arm repository is a concrete code-reading target for inverse kinematics, collision and docking. Treat its described capabilities as repository claims until inspected or reproduced. Do not silently substitute mods for vanilla mechanisms.

## 7. Research possibility landscape

| Capability family | Generative research question |
|---|---|
| Locomotion | How can a four-way flyer change direction without rotating its blocks? |
| Actuation and adhesion | How can a large lift distribute its motion across piston-limited groups? |
| Manipulation | Can a solid block be passed between two piston-powered arms? |
| Embodied control | Can a robot detect and recover from a stalled stroke without external intervention? |
| Transportation | How can a honey conveyor advance cargo across repeated reciprocating motion? |
| Construction and excavation | Can a flying robot deploy a permanent bridge across a ravine? |
| Reconfiguration | Can independent flyers dock, work together and separate again? |
| Replication | Which missing placement and assembly capabilities prevent full vanilla self-reproduction? |
| Automated invention | Can a program find a previously unseen mechanism and verify it in-game? |
| Cross-substrate transfer | Which advantages of a physical voxel robot survive translation to Minecraft, and vice versa? |

The question tree at [Investigations/minecraft-robotics](Investigations/minecraft-robotics/) elaborates these directions. Start with a small documented flyer, an extender, a multi-engine lift and a docking shuttle: they expose different constituent capabilities without first building a general robotics platform.
