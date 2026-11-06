# Ecosystem / projects to improve from

[Home](https://github.com/Herbertofury/Enderloom/wiki/Home) / [Checklist](https://github.com/Herbertofury/Enderloom/wiki/Checklist) / [Architecture](https://github.com/Herbertofury/Enderloom/wiki/Architecture) / [Ecosystem](https://github.com/Herbertofury/Enderloom/wiki/Ecosystem) / [Source map](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)

> Integrate useful capability, not every dependency. Every selected tool needs exact provenance and proof.

## Integration priorities

| Project | Role | Integration requirement |
| :--- | :--- | :--- |
| [reqsery/mc-mod-porter](https://github.com/reqsery/mc-mod-porter) | Source integration | Full separate user permission; ingest useful corpus, harden rewrites, retain notices and exact provenance. |
| [champmk/modforge](https://github.com/champmk/modforge) | Mapping truth | Descriptor-qualified/JAR-verified resolver and differential fixtures; not semantic parity by itself. |
| [Bownlux/Retromod](https://github.com/Bownlux/Retromod) | JAR transformations | Pair-specific managed backend; preserve nested inputs and truthfully separate modified JAR from native port. |
| [Sinytra/Adapter](https://github.com/Sinytra/Adapter) | Mixin adaptation | Focused dynamic Mixin repair corpus and tested adapters; prove injection semantics. |
| [stonecutter-versioning/stonecutter](https://github.com/stonecutter-versioning/stonecutter) | Build matrix | Real shared multi-version workspaces beneath the canonical semantic project. |
| [isXander/modstitch](https://github.com/isXander/modstitch) | Build matrix | Unified modern loader workspace conventions, capability-probed per target. |
| [isXander/modstitch-toolkit](https://github.com/isXander/modstitch-toolkit) | Build matrix | Access, metadata, repositories and source-set conventions, not hand-written duplicates. |
| [FabricMC/mapping-io](https://github.com/FabricMC/mapping-io) | Mapping | Mapping format/tree/visitor primitives and differential parser coverage. |
| [FabricMC/tiny-remapper](https://github.com/FabricMC/tiny-remapper) | Mapping | Bytecode remapping with exact classpath and mapping provenance. |
| [neoforged/AutoRenamingTool](https://github.com/neoforged/AutoRenamingTool) | Mapping | Forge-family inheritance/remap pipeline; compare overlap with canonical resolver. |
| [neoforged/NeoFormRuntime](https://github.com/neoforged/NeoFormRuntime) | Build/source | Official artifact/classpath/source execution and immutable cache. |
| [neoforged/JavaSourceTransformer](https://github.com/neoforged/JavaSourceTransformer) | Source | Headless structured Java transformations; avoid global text replacement. |
| [Vineflower/vineflower](https://github.com/Vineflower/vineflower) | Source recovery | Primary authorized decompilation with bytecode/source/runtime reconciliation. |
| [leibnitz27/cfr](https://github.com/leibnitz27/cfr) | Source recovery | Differential recovery when source reconstruction is ambiguous. |
| [badasintended/ravel](https://github.com/badasintended/ravel) | Source | Java/Kotlin/Mixin/access mapping route; automate, not a manual IDE handoff. |
| [unimined/Unimined](https://github.com/unimined/Unimined) | Historical builds | Wide historical backend; preserve exact supported target constraints. |
| [unimined/JvmDowngrader](https://github.com/unimined/JvmDowngrader) | Backport | Classfile/API compatibility where source semantics are valid; native linkage still required. |
| [GTNewHorizons/RetroFuturaGradle](https://github.com/GTNewHorizons/RetroFuturaGradle) | Historical builds | Purpose-built historical Forge workspace support. |
| [GeyserMC/PackConverter](https://github.com/GeyserMC/PackConverter) | Resources | Resource converter, not complete gameplay translation; harden missing paths. |
| [GeyserMC/Rainbow](https://github.com/GeyserMC/Rainbow) | Resources | Runtime/resource custom-content extraction; reconcile full census, not observed inventory alone. |
| [Bedrock-OSS/regolith](https://github.com/Bedrock-OSS/regolith) | Bedrock build | Owned filter/build pipeline; isolate executable filters. |
| [bridge-core/dash-compiler](https://github.com/bridge-core/dash-compiler) | Bedrock build | Embedded/headless compiler, not an unrelated editor fork. |
| [mcbeet/beet](https://github.com/mcbeet/beet) | Packs/commands | Current Beet/Mecha source pipeline and command validation. |
| [SpyglassMC/Spyglass](https://github.com/SpyglassMC/Spyglass) | Diagnostics | Structured data-pack language diagnostics linked to real runtime tests. |
| [JannisX11/blockbench](https://github.com/JannisX11/blockbench) | Visual codecs | Model/UV/animation round-trip reference and real assets. |
| [VAST-AI-Research/AniGen](https://github.com/VAST-AI-Research/AniGen) | Concept -> rig | Single-image animate-ready mesh/skeleton/skinning challenger; exact third-party/model licenses remain gated. |
| [VAST-AI-Research/SkinTokens](https://github.com/VAST-AI-Research/SkinTokens) | Auto-rigging | Current TokenRig skeleton + skin-weight challenger and UniRig successor; benchmark on Minecraft creature fixtures. |
| [Isabella98Liu/RigAnything](https://github.com/Isabella98Liu/RigAnything) | Auto-rigging | Independent template-free skeleton/skinning oracle for unusual assets. |
| [microsoft/TRELLIS.2](https://github.com/microsoft/TRELLIS.2) | 3D generation | Current high-fidelity image-to-3D/PBR challenger; Minecraftization remains a separate measured stage. |
| [VAST-AI-Research/TripoSG](https://github.com/VAST-AI-Research/TripoSG) | 3D generation | High-fidelity image/scribble-to-3D challenger with face-budget control. |
| [Tencent-Hunyuan/Hunyuan3D-Part](https://github.com/Tencent-Hunyuan/Hunyuan3D-Part) | Part decomposition | Semantic part segmentation/decomposition proposal stage before editable Minecraft hierarchy. |
| [wgsxm/PartCrafter](https://github.com/wgsxm/PartCrafter) | Part generation | Structured multi-part generation challenger for separable creature/prop components. |
| [buaacyw/MeshAnythingV2](https://github.com/buaacyw/MeshAnythingV2) | Retopology | Artist-like low-face topology challenger; compare against deterministic remesh/simplification. |
| [MopicMP/gltf-to-minecraft](https://github.com/MopicMP/gltf-to-minecraft) | Minecraftization | glTF/GLB -> Minecraft cubes/GeckoLib/Bedrock/CPM bridge with animation and atlas handling. |
| [toxicity188/BetterModel](https://github.com/toxicity188/BetterModel) | Model runtime | Bedrock-style Java model benchmark for meshes, Molang, IK, locators, player/armor and synchronization. |
| [tomalbrc/blockbench-import-library](https://github.com/tomalbrc/blockbench-import-library) | Model runtime | bbmodel/ajmodel + Molang/effects/variants/locators and efficient virtual-display compatibility reference. |
| [Animated-Java/animated-java](https://github.com/Animated-Java/animated-java) | Animation tooling | Rich Java Blockbench animation semantics; AGPL means adapter/oracle unless distribution deliberately complies. |
| [Engine-Room/Flywheel](https://github.com/Engine-Room/Flywheel) | Rendering performance | GPU instancing/shader architecture challenger for high-detail crowds. |
| [FoundryMC/Veil](https://github.com/FoundryMC/Veil) | Advanced rendering | Optional advanced rendering/tooling challenger; verify exact target compatibility. |
| [zeux/meshoptimizer](https://github.com/zeux/meshoptimizer) | Mesh performance | Offline mesh cache/fetch/overdraw/simplification/LOD preprocessing candidate. |
| [jpcy/xatlas](https://github.com/jpcy/xatlas) | UV tooling | Deterministic UV chart/unwrap/atlas candidate for mesh-assisted assets. |
| [vrm-c/vrm-specification](https://github.com/vrm-c/vrm-specification) | Secondary motion | SpringBone semantics baseline for hair/vines/tails/cloth plus Enderloom extensions. |
| [xloveee/jiggle-physics](https://github.com/xloveee/jiggle-physics) | Secondary motion | Weight-painted soft-region + damped spring reference for optional mesh deformation. |
| [Low-Drag-MC/Photon](https://github.com/Low-Drag-MC/Photon) | VFX reference | Powerful VFX/editor benchmark; current non-commercial licensing makes source reuse rights-gated. |
| [team-abnormals/blueprint](https://github.com/team-abnormals/blueprint) | Animation runtime | Endimator is a lightweight native animation lane/oracle for simpler Java entities. |
| [FoundationGames/JsonEM](https://github.com/FoundationGames/JsonEM) | Model introspection | JSON entity model dump/load reference for live model inventory and resource-defined fixtures. |
| [Gamepiaynmo/CustomPlayerModel](https://github.com/Gamepiaynmo/CustomPlayerModel) | Model physics | Independent Java JSON model/scripting/particle/physics runtime for players and other entities. |
| [mchorse/bbs-mod](https://github.com/mchorse/bbs-mod) | Animation studio reference | Archived Minecraft animation studio; mine behavior/fixtures, do not adopt as current runtime dependency. |
| [BBS-Engine/bbs](https://github.com/BBS-Engine/bbs) | Animation studio | Active Java voxel animation-studio architecture for timeline/camera/model-preview ideas. |
| [FiguraMC/figura-core](https://github.com/FiguraMC/figura-core) | Avatar architecture | Minecraft-independent Figura core is a portability/reference lane for Enderloom model runtime. |
| [FiguraMC/figura-client](https://github.com/FiguraMC/figura-client) | Avatar architecture | Thin Minecraft/version integration reference for portable model/avatar logic. |
| [FiguraMC/figura-molang](https://github.com/FiguraMC/figura-molang) | Expressions | Current Figura Molang-like expression module is a differential parser/evaluator reference. |
| [AlexModGuy/Citadel](https://github.com/AlexModGuy/Citadel) | Legacy animation reference | Mature hierarchical/default-pose model utilities; reference/fixture rather than preferred modern backend. |
| [Seed3D/Puppeteer](https://github.com/Seed3D/Puppeteer) | Rig + motion | Automatic rigging plus video-guided animation challenger; map generated motion into canonical gameplay-safe animation contracts. |
| [jasongzy/Make-It-Animatable](https://github.com/jasongzy/Make-It-Animatable) | Auto-rigging | MIT MIA v2 challenger for joints, weights and pose generation on mesh inputs. |
| [vlongle/articulate-anything](https://github.com/vlongle/articulate-anything) | Articulation | Joint/link/axis inference challenger for props, machinery and nonstandard articulated assets. |
| [Anytop2025/Anytop](https://github.com/Anytop2025/Anytop) | Motion generation | Arbitrary-topology motion generation/inpainting after a valid canonical rig exists. |
| [Patbox/polymer](https://github.com/Patbox/polymer) | Server-side export | Virtual-entity/resource-pack compatibility backend; optional export, not native-client runtime authority. |
| [MehVahdJukaar/polytone](https://github.com/MehVahdJukaar/polytone) | Biome phenotype | Colormap/biome-effect/resource-pack compatibility reference for modded-biome atmosphere. |
| [SuperMartijn642/Fusion](https://github.com/SuperMartijn642/Fusion) | Resource models | Additional texture/model-type compatibility lane for generated blocks/items/environments. |
| [IrisShaders/Iris](https://github.com/IrisShaders/Iris) | PBR/shaders | Shader compatibility and performance lane; preserve rich materials with vanilla fallback. |
| [minecraft-library/vanilla-reference-harness](https://github.com/minecraft-library/vanilla-reference-harness) | Visual QA | Deterministic real-client reference-render pattern for byte/image-diff regression fixtures. |
| [jasonjgardner/blockbench-mcp-plugin](https://github.com/jasonjgardner/blockbench-mcp-plugin) | Blockbench automation | Live + headless bbmodel edit/validate/convert/render architecture; GPL source reuse must remain license-compatible. |
| [sosadly/blockbench-mcp](https://github.com/sosadly/blockbench-mcp) | Blockbench automation | MIT modeling/texture/rig/animation toolset with procedural detail and measurable reference/rig/animation QA gates. |
| [velthoric/Velthoric](https://github.com/velthoric/Velthoric) | Optional physics | Minecraft Jolt integration challenger for real soft-body/rope/joint workloads; not the default cosmetic motion path. |
| [stephengold/jolt-jni](https://github.com/stephengold/jolt-jni) | Optional physics | MIT low-level JVM Jolt/V-HACD bindings for capability-selected native physics. |
| [felippeomgt/mymeshy](https://github.com/felippeomgt/mymeshy) | Asset pipeline | Local-first generation/texturing/UV/PBR/export/MCP and VRAM-aware provider execution patterns. |
| [OpenX-Inc/clay](https://github.com/OpenX-Inc/clay) | Asset pipeline | Swappable provider registry plus game-ready retopo/LOD/collision/bake/rig/material/texture/export stages. |
| [InFaNsO/AssetForge](https://github.com/InFaNsO/AssetForge) | Asset pipeline | Stage-separated game-asset core with Blender shell, resolver/provenance and headless-testable contracts. |
| [3DTopia/MVPaint](https://github.com/3DTopia/MVPaint) | Texturing | Multi-view synchronized generation, inpainting and UV seam refinement challenger. |
| [LIU-Yuxin/SyncMVD](https://github.com/LIU-Yuxin/SyncMVD) | Texturing | MIT synchronized multi-view texture challenger and seam-consistency oracle. |
| [OpenTexture/Paint3D](https://github.com/OpenTexture/Paint3D) | Texturing | Apache-2.0 lighting-less UV texturing reference for relightable materials. |
| [CVMI-Lab/TEXGen](https://github.com/CVMI-Lab/TEXGen) | Texturing | UV-domain generative texture challenger; exact model rights gated before promotion. |
| [Joey-Jang/StableMaterials](https://github.com/Joey-Jang/StableMaterials) | Materials | Tileable PBR material proposal challenger; exact model/code rights gated before promotion. |
| [bytedance/Hi3DGen](https://github.com/bytedance/Hi3DGen) | 3D generation | MIT high-fidelity image-to-geometry challenger using normal bridging. |
| [donmccurdy/glTF-Transform](https://github.com/donmccurdy/glTF-Transform) | Interchange | MIT reproducible glTF editing/optimization/resampling SDK and CLI. |
| [KhronosGroup/glTF-Validator](https://github.com/KhronosGroup/glTF-Validator) | Interchange | Official structural/binary/animation/material glTF validation gate. |
| [Glitchfiend/TerraBlender](https://github.com/Glitchfiend/TerraBlender) | Biome discovery | Major multi-loader biome-placement ecosystem with current 26.3 lineage. |
| [TerraformersMC/Biolith](https://github.com/TerraformersMC/Biolith) | Biome discovery | Multi-loader biome/sub-biome/surface-rule enrichment adapter. |
| [Apollounknowndev/lithostitched](https://github.com/Apollounknowndev/lithostitched) | Worldgen discovery | Data-driven worldgen compatibility/configuration enrichment adapter. |
| [PolyhedralDev/Terra](https://github.com/PolyhedralDev/Terra) | Worldgen discovery | Config-driven/nonstandard biome-provider fixture and discovery enrichment source. |
| [unnamed/mocha](https://github.com/unnamed/mocha) | Molang | Parser/evaluator/compiler comparisons with state/timing/thread correctness. |
| [HiveGamesOSS/Chunker](https://github.com/HiveGamesOSS/Chunker) | Worlds | Staged exact-pair world translation, full field reconciliation and rollback. |
| [kbinani/je2be-core](https://github.com/kbinani/je2be-core) | Worlds | Alternative/differential world backend; never a mod-code translator. |
| [Amulet-Team/PyMCTranslate](https://github.com/Amulet-Team/PyMCTranslate) | Rights constrained | Current-source reuse requires applicable grant; Reqsery permission does not apply. |
| [PatchworkMC/patchwork-patcher](https://github.com/PatchworkMC/patchwork-patcher) | Historical reference | Archived ideas/fixtures, not primary production dependency. |
| [meza/Stonecraft](https://github.com/meza/Stonecraft) | Reference/licensing | Study useful conventions; exact license/distribution decision before source merge. |
| [lucko/spark](https://github.com/lucko/spark) | Performance | Real runtime profiling adapter; control measurement overhead. |

## Integration rules

A library, managed CLI, vendored source, differential oracle or fixture-only role is chosen by demonstrated capability and rights. A registry entry is not a completed required integration. Select one primary backend per job and escalate only affected work to alternatives; do not run every engine unnecessarily.

Keep MC Mod Porter's separate user grant and attribution. Do not transfer it to EpikBoxxy's PortKit, PyMCTranslate, commercial assets or model weights. Distinguish anchapin/portkit from the unrelated AutoPort listing. Follow maintainer-declared moves such as Mecha and Fabric Class Tweaker. Preserve restricted candidates without ingesting their code and use lawful alternatives.

**Freshness:** these are source-derived integration candidates, not a new assertion of the latest release or current compatibility. At implementation, resolve exact source/version/license, run real fixtures and keep the evidence. No compatible badge can be inherited from another mod or target.

## Additional source-linked projects

- [0x676e67/effectum](https://github.com/0x676e67/effectum) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#0x676e67-effectum).
- [aboutcode-org/scancode-toolkit](https://github.com/aboutcode-org/scancode-toolkit) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#aboutcode-org-scancode-toolkit).
- [actions/attest](https://github.com/actions/attest) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#actions-attest).
- [anchapin/portkit](https://github.com/anchapin/portkit) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#anchapin-portkit).
- [apache/maven-resolver](https://github.com/apache/maven-resolver) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#apache-maven-resolver).
- [apalis-dev/apalis-sqlite](https://github.com/apalis-dev/apalis-sqlite) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#apalis-dev-apalis-sqlite).
- [architectury/architectury-api](https://github.com/architectury/architectury-api) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#architectury-architectury-api).
- [architectury/architectury-loom](https://github.com/architectury/architectury-loom) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#architectury-architectury-loom).
- [architectury/architectury-transformer](https://github.com/architectury/architectury-transformer) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#architectury-architectury-transformer).
- [arthurprs/quick-cache](https://github.com/arthurprs/quick-cache) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#arthurprs-quick-cache).
- [assimp/assimp](https://github.com/assimp/assimp) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#assimp-assimp).
- [ast-grep/ast-grep](https://github.com/ast-grep/ast-grep) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ast-grep-ast-grep).
- [async-profiler/async-profiler](https://github.com/async-profiler/async-profiler) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#async-profiler-async-profiler).
- [ATLauncher/ATLauncher](https://github.com/ATLauncher/ATLauncher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#atlauncher-atlauncher).
- [azalea-rs/simdnbt](https://github.com/azalea-rs/simdnbt) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#azalea-rs-simdnbt).
- [AzureDoom/AzureLib](https://github.com/AzureDoom/AzureLib) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#azuredoom-azurelib).
- [Bawnorton/MixinSquared](https://github.com/Bawnorton/MixinSquared) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#bawnorton-mixinsquared).
- [bernie-g/geckolib](https://github.com/bernie-g/geckolib) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#bernie-g-geckolib).
- [BLAKE3-team/BLAKE3](https://github.com/BLAKE3-team/BLAKE3) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#blake3-team-blake3).
- [bnjbvr/cargo-machete](https://github.com/bnjbvr/cargo-machete) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#bnjbvr-cargo-machete).
- [booky10/StackDeobfuscator](https://github.com/booky10/StackDeobfuscator) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#booky10-stackdeobfuscator).
- [bridge-core/deno-dash-compiler](https://github.com/bridge-core/deno-dash-compiler) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#bridge-core-deno-dash-compiler).
- [BrilliantTeam/Minecraft-ResourcePack-Migrator](https://github.com/BrilliantTeam/Minecraft-ResourcePack-Migrator) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#brilliantteam-minecraft-resourcepack-migrator).
- [bytecodealliance/wasmtime](https://github.com/bytecodealliance/wasmtime) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#bytecodealliance-wasmtime).
- [CadixDev/Lorenz](https://github.com/CadixDev/Lorenz) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cadixdev-lorenz).
- [CadixDev/Mercury](https://github.com/CadixDev/Mercury) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cadixdev-mercury).
- [CadixDev/MercuryMixin](https://github.com/CadixDev/MercuryMixin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cadixdev-mercurymixin).
- [cberner/redb](https://github.com/cberner/redb) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cberner-redb).
- [CheetahStimulate/creeper-overhaul-mc-mod](https://github.com/CheetahStimulate/creeper-overhaul-mc-mod) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cheetahstimulate-creeper-overhaul-mc-mod).
- [classgraph/classgraph](https://github.com/classgraph/classgraph) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#classgraph-classgraph).
- [CleanroomMC/Cleanroom](https://github.com/CleanroomMC/Cleanroom) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cleanroommc-cleanroom).
- [CleanroomMC/MixinBooter](https://github.com/CleanroomMC/MixinBooter) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cleanroommc-mixinbooter).
- [CleanroomMC/Scalar](https://github.com/CleanroomMC/Scalar) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cleanroommc-scalar).
- [CloudburstMC/NBT](https://github.com/CloudburstMC/NBT) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cloudburstmc-nbt).
- [Col-E/Recaf](https://github.com/Col-E/Recaf) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#col-e-recaf).
- [comp500/mixintrace](https://github.com/comp500/mixintrace) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#comp500-mixintrace).
- [ComunidadAylas/PackSquash](https://github.com/ComunidadAylas/PackSquash) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#comunidadaylas-packsquash).
- [Creators-of-Create/Ponder](https://github.com/Creators-of-Create/Ponder) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#creators-of-create-ponder).
- [Creators-of-Create/wiki](https://github.com/Creators-of-Create/wiki) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#creators-of-create-wiki).
- [CycloneDX/cyclonedx-gradle-plugin](https://github.com/CycloneDX/cyclonedx-gradle-plugin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cyclonedx-cyclonedx-gradle-plugin).
- [Cykooz/fast_image_resize](https://github.com/Cykooz/fast_image_resize) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#cykooz-fast-image-resize).
- [deniz-blue/mcman](https://github.com/deniz-blue/mcman) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#deniz-blue-mcman).
- [DepthAnything/Depth-Anything-V2](https://github.com/DepthAnything/Depth-Anything-V2) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#depthanything-depth-anything-v2).
- [DioxusLabs/dioxus](https://github.com/DioxusLabs/dioxus) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#dioxuslabs-dioxus).
- [divvun/bidiff](https://github.com/divvun/bidiff) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#divvun-bidiff).
- [ebiggers/libdeflate](https://github.com/ebiggers/libdeflate) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ebiggers-libdeflate).
- [eclipse-jdtls/eclipse.jdt.ls](https://github.com/eclipse-jdtls/eclipse.jdt.ls) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#eclipse-jdtls-eclipse-jdt-ls).
- [EmanuelNorsk/turnleaf](https://github.com/EmanuelNorsk/turnleaf) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#emanuelnorsk-turnleaf).
- [EmbarkStudios/cargo-deny](https://github.com/EmbarkStudios/cargo-deny) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#embarkstudios-cargo-deny).
- [embeddedt/ModernFix](https://github.com/embeddedt/ModernFix) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#embeddedt-modernfix).
- [extism/extism](https://github.com/extism/extism) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#extism-extism).
- [Fabricators-of-Create/Porting-Lib](https://github.com/Fabricators-of-Create/Porting-Lib) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricators-of-create-porting-lib).
- [FabricMC/class-tweaker](https://github.com/FabricMC/class-tweaker) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-class-tweaker).
- [FabricMC/Enigma](https://github.com/FabricMC/Enigma) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-enigma).
- [FabricMC/fabric-docs](https://github.com/FabricMC/fabric-docs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-fabric-docs).
- [FabricMC/fabric-tooling](https://github.com/FabricMC/fabric-tooling) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-fabric-tooling).
- [FabricMC/intermediary](https://github.com/FabricMC/intermediary) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-intermediary).
- [FabricMC/Matcher](https://github.com/FabricMC/Matcher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-matcher).
- [FabricMC/MercuryMixin](https://github.com/FabricMC/MercuryMixin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-mercurymixin).
- [FabricMC/stitch](https://github.com/FabricMC/stitch) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-stitch).
- [FabricMC/unpick](https://github.com/FabricMC/unpick) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fabricmc-unpick).
- [facebookresearch/sam2](https://github.com/facebookresearch/sam2) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#facebookresearch-sam2).
- [Fenixin/Minecraft-Region-Fixer](https://github.com/Fenixin/Minecraft-Region-Fixer) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fenixin-minecraft-region-fixer).
- [FiguraMC/Figura](https://github.com/FiguraMC/Figura) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#figuramc-figura).
- [fjall-rs/fjall](https://github.com/fjall-rs/fjall) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fjall-rs-fjall).
- [foyer-rs/foyer](https://github.com/foyer-rs/foyer) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#foyer-rs-foyer).
- [Fuzss/forge-config-api-port](https://github.com/Fuzss/forge-config-api-port) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fuzss-forge-config-api-port).
- [FxMorin/MoreCulling](https://github.com/FxMorin/MoreCulling) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#fxmorin-moreculling).
- [Goldorion/Fabric-Generator-MCreator](https://github.com/Goldorion/Fabric-Generator-MCreator) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#goldorion-fabric-generator-mcreator).
- [google/osv-scanner](https://github.com/google/osv-scanner) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#google-osv-scanner).
- [gorilla-devs/ferium](https://github.com/gorilla-devs/ferium) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#gorilla-devs-ferium).
- [gorilla-devs/GDLauncher-Carbon](https://github.com/gorilla-devs/GDLauncher-Carbon) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#gorilla-devs-gdlauncher-carbon).
- [gradle/gradle-profiler](https://github.com/gradle/gradle-profiler) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#gradle-gradle-profiler).
- [GTNewHorizons/RetroFuturaBootstrap](https://github.com/GTNewHorizons/RetroFuturaBootstrap) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#gtnewhorizons-retrofuturabootstrap).
- [headlesshq/headlessmc](https://github.com/headlesshq/headlessmc) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#headlesshq-headlessmc).
- [headlesshq/mc-runtime-test](https://github.com/headlesshq/mc-runtime-test) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#headlesshq-mc-runtime-test).
- [headlesshq/mc-runtime-test-mod](https://github.com/headlesshq/mc-runtime-test-mod) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#headlesshq-mc-runtime-test-mod).
- [headlesshq/mc-server-test](https://github.com/headlesshq/mc-server-test) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#headlesshq-mc-server-test).
- [helix-editor/nucleo](https://github.com/helix-editor/nucleo) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#helix-editor-nucleo).
- [Hexeption/MCP-Reborn](https://github.com/Hexeption/MCP-Reborn) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#hexeption-mcp-reborn).
- [hickory-dns/hickory-dns](https://github.com/hickory-dns/hickory-dns) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#hickory-dns-hickory-dns).
- [HMCL-dev/HMCL](https://github.com/HMCL-dev/HMCL) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#hmcl-dev-hmcl).
- [horizon-rust/horizon](https://github.com/horizon-rust/horizon) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#horizon-rust-horizon).
- [ibraheemdev/papaya](https://github.com/ibraheemdev/papaya) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ibraheemdev-papaya).
- [in-toto/attestation](https://github.com/in-toto/attestation) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#in-toto-attestation).
- [INRIA/spoon](https://github.com/INRIA/spoon) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#inria-spoon).
- [IrisShaders/docs](https://github.com/IrisShaders/docs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#irisshaders-docs).
- [itzg/mc-image-helper](https://github.com/itzg/mc-image-helper) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#itzg-mc-image-helper).
- [itzg/rcon-cli](https://github.com/itzg/rcon-cli) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#itzg-rcon-cli).
- [JakobDev/minecraft-launcher-lib](https://github.com/JakobDev/minecraft-launcher-lib) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#jakobdev-minecraft-launcher-lib).
- [JannisX11/blockbench-plugins](https://github.com/JannisX11/blockbench-plugins) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#jannisx11-blockbench-plugins).
- [jaredlll08/MultiLoader-Template](https://github.com/jaredlll08/MultiLoader-Template) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#jaredlll08-multiloader-template).
- [jarettr/intermed](https://github.com/jarettr/intermed) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#jarettr-intermed).
- [juraj-hrivnak/Pakku](https://github.com/juraj-hrivnak/Pakku) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#juraj-hrivnak-pakku).
- [KiltMC/Kilt](https://github.com/KiltMC/Kilt) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kiltmc-kilt).
- [KiltMC/KnitLoader](https://github.com/KiltMC/KnitLoader) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kiltmc-knitloader).
- [Kira-NT/mc-publish](https://github.com/Kira-NT/mc-publish) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kira-nt-mc-publish).
- [KnechtUnrecht/IHP](https://github.com/KnechtUnrecht/IHP) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#knechtunrecht-ihp).
- [Kobzol/cargo-pgo](https://github.com/Kobzol/cargo-pgo) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kobzol-cargo-pgo).
- [KosmX/minecraftPlayerAnimator](https://github.com/KosmX/minecraftPlayerAnimator) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kosmx-minecraftplayeranimator).
- [KostromDan/Crash-Assistant](https://github.com/KostromDan/Crash-Assistant) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kostromdan-crash-assistant).
- [Kotori316/SLP](https://github.com/Kotori316/SLP) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#kotori316-slp).
- [Legacy-Fabric/Legacy-Intermediaries](https://github.com/Legacy-Fabric/Legacy-Intermediaries) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#legacy-fabric-legacy-intermediaries).
- [leptos-rs/leptos](https://github.com/leptos-rs/leptos) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#leptos-rs-leptos).
- [LlamaLad7/MixinExtras](https://github.com/LlamaLad7/MixinExtras) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#llamalad7-mixinextras).
- [LodestarMC/Lodestone](https://github.com/LodestarMC/Lodestone) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#lodestarmc-lodestone).
- [lucko/spark-docs](https://github.com/lucko/spark-docs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#lucko-spark-docs).
- [manifold-systems/manifold](https://github.com/manifold-systems/manifold) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#manifold-systems-manifold).
- [mcbeet/mecha](https://github.com/mcbeet/mecha) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mcbeet-mecha).
- [MCCTeam/Minecraft-Console-Client](https://github.com/MCCTeam/Minecraft-Console-Client) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mccteam-minecraft-console-client).
- [McModLauncher/bootstraplauncher](https://github.com/McModLauncher/bootstraplauncher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mcmodlauncher-bootstraplauncher).
- [McModLauncher/modlauncher](https://github.com/McModLauncher/modlauncher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mcmodlauncher-modlauncher).
- [McModLauncher/securejarhandler](https://github.com/McModLauncher/securejarhandler) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mcmodlauncher-securejarhandler).
- [MCPHackers/RetroDebugInjector](https://github.com/MCPHackers/RetroDebugInjector) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mcphackers-retrodebuginjector).
- [MCreator/MCreator](https://github.com/MCreator/MCreator) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mcreator-mcreator).
- [md-5/SpecialSource](https://github.com/md-5/SpecialSource) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#md-5-specialsource).
- [meza/Stonecraft-template](https://github.com/meza/Stonecraft-template) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#meza-stonecraft-template).
- [Microck/jarspect](https://github.com/Microck/jarspect) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#microck-jarspect).
- [microsoft/minecraft-gametests](https://github.com/microsoft/minecraft-gametests) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#microsoft-minecraft-gametests).
- [microsoft/minecraft-scripting-samples](https://github.com/microsoft/minecraft-scripting-samples) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#microsoft-minecraft-scripting-samples).
- [microsoft/rust_win_etw](https://github.com/microsoft/rust_win_etw) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#microsoft-rust-win-etw).
- [microsoft/tracing-etw](https://github.com/microsoft/tracing-etw) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#microsoft-tracing-etw).
- [microsoft/TRELLIS](https://github.com/microsoft/TRELLIS) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#microsoft-trellis).
- [MilkdromedaStudios/Octo-Loader](https://github.com/MilkdromedaStudios/Octo-Loader) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#milkdromedastudios-octo-loader).
- [minecraft-dev/MinecraftDev](https://github.com/minecraft-dev/MinecraftDev) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraft-dev-minecraftdev).
- [MinecraftForge/BinaryPatcher](https://github.com/MinecraftForge/BinaryPatcher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraftforge-binarypatcher).
- [MinecraftForge/ForgeFlower](https://github.com/MinecraftForge/ForgeFlower) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraftforge-forgeflower).
- [MinecraftForge/MCPConfig](https://github.com/MinecraftForge/MCPConfig) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraftforge-mcpconfig).
- [MinecraftForge/renamer](https://github.com/MinecraftForge/renamer) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraftforge-renamer).
- [MinecraftForge/Srg2Source](https://github.com/MinecraftForge/Srg2Source) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraftforge-srg2source).
- [MinecraftForge/SrgUtils](https://github.com/MinecraftForge/SrgUtils) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#minecraftforge-srgutils).
- [misode/mcmeta](https://github.com/misode/mcmeta) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#misode-mcmeta).
- [misode/misode.github.io](https://github.com/misode/misode.github.io) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#misode-misode-github-io).
- [misode/technical-changes](https://github.com/misode/technical-changes) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#misode-technical-changes).
- [ModificationStation/StationAPI](https://github.com/ModificationStation/StationAPI) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#modificationstation-stationapi).
- [modmuss50/mod-publish-plugin](https://github.com/modmuss50/mod-publish-plugin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#modmuss50-mod-publish-plugin).
- [modrinth/daedalus](https://github.com/modrinth/daedalus) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#modrinth-daedalus).
- [modrinth/minotaur](https://github.com/modrinth/minotaur) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#modrinth-minotaur).
- [Mojang/bedrock-protocol-docs](https://github.com/Mojang/bedrock-protocol-docs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mojang-bedrock-protocol-docs).
- [Mojang/bedrock-samples](https://github.com/Mojang/bedrock-samples) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mojang-bedrock-samples).
- [Mojang/DataFixerUpper](https://github.com/Mojang/DataFixerUpper) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mojang-datafixerupper).
- [moka-rs/moka](https://github.com/moka-rs/moka) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#moka-rs-moka).
- [mozilla/cargo-vet](https://github.com/mozilla/cargo-vet) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mozilla-cargo-vet).
- [mozilla/sccache](https://github.com/mozilla/sccache) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mozilla-sccache).
- [mstange/samply](https://github.com/mstange/samply) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#mstange-samply).
- [naelstrof/JigglePhysics](https://github.com/naelstrof/JigglePhysics) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#naelstrof-jigglephysics).
- [neoforged/AccessTransformers](https://github.com/neoforged/AccessTransformers) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-accesstransformers).
- [neoforged/FancyModLoader](https://github.com/neoforged/FancyModLoader) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-fancymodloader).
- [neoforged/InstallerTools](https://github.com/neoforged/InstallerTools) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-installertools).
- [neoforged/JarCompatibilityChecker](https://github.com/neoforged/JarCompatibilityChecker) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-jarcompatibilitychecker).
- [neoforged/ModDevGradle](https://github.com/neoforged/ModDevGradle) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-moddevgradle).
- [neoforged/NeoForge](https://github.com/neoforged/NeoForge) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-neoforge).
- [neoforged/NeoForm](https://github.com/neoforged/NeoForm) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#neoforged-neoform).
- [nextest-rs/nextest](https://github.com/nextest-rs/nextest) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#nextest-rs-nextest).
- [nickbabcock/rawzip](https://github.com/nickbabcock/rawzip) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#nickbabcock-rawzip).
- [nlfiedler/fastcdc-rs](https://github.com/nlfiedler/fastcdc-rs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#nlfiedler-fastcdc-rs).
- [nothub/mrpack-install](https://github.com/nothub/mrpack-install) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#nothub-mrpack-install).
- [notify-rs/notify](https://github.com/notify-rs/notify) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#notify-rs-notify).
- [obi1kenobi/cargo-semver-checks](https://github.com/obi1kenobi/cargo-semver-checks) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#obi1kenobi-cargo-semver-checks).
- [Ocelot5836/molang-compiler](https://github.com/Ocelot5836/molang-compiler) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ocelot5836-molang-compiler).
- [oliveryasuna/modkit](https://github.com/oliveryasuna/modkit) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#oliveryasuna-modkit).
- [openjdk/sigtest](https://github.com/openjdk/sigtest) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#openjdk-sigtest).
- [openrewrite/rewrite](https://github.com/openrewrite/rewrite) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#openrewrite-rewrite).
- [OpenShock/Integrations.Minecraft](https://github.com/OpenShock/Integrations.Minecraft) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#openshock-integrations-minecraft).
- [openSUSE/libsolv](https://github.com/openSUSE/libsolv) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#opensuse-libsolv).
- [OrnitheMC/calamus](https://github.com/OrnitheMC/calamus) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ornithemc-calamus).
- [OrnitheMC/feather](https://github.com/OrnitheMC/feather) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ornithemc-feather).
- [OrnitheMC/ploceus](https://github.com/OrnitheMC/ploceus) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#ornithemc-ploceus).
- [oss-review-toolkit/ort](https://github.com/oss-review-toolkit/ort) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#oss-review-toolkit-ort).
- [P3pp3rF1y/SophisticatedBackpacks](https://github.com/P3pp3rF1y/SophisticatedBackpacks) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#p3pp3rf1y-sophisticatedbackpacks).
- [P3pp3rF1y/SophisticatedCore](https://github.com/P3pp3rF1y/SophisticatedCore) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#p3pp3rf1y-sophisticatedcore).
- [PacifistMC/Forgix](https://github.com/PacifistMC/Forgix) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#pacifistmc-forgix).
- [packwiz/packwiz](https://github.com/packwiz/packwiz) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#packwiz-packwiz).
- [PaperMC/codebook](https://github.com/PaperMC/codebook) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#papermc-codebook).
- [PaperMC/mache](https://github.com/PaperMC/mache) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#papermc-mache).
- [PaperMC/Paper](https://github.com/PaperMC/Paper) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#papermc-paper).
- [PaperMC/paperweight](https://github.com/PaperMC/paperweight) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#papermc-paperweight).
- [PaperMC/ParchmentMappings](https://github.com/PaperMC/ParchmentMappings) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#papermc-parchmentmappings).
- [PaperMC/unpick-definitions](https://github.com/PaperMC/unpick-definitions) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#papermc-unpick-definitions).
- [ParchmentMC/Parchment](https://github.com/ParchmentMC/Parchment) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#parchmentmc-parchment).
- [PatchworkMC/patchwork-api](https://github.com/PatchworkMC/patchwork-api) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#patchworkmc-patchwork-api).
- [pop4959/Chunky](https://github.com/pop4959/Chunky) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#pop4959-chunky).
- [prefix-dev/resolvo](https://github.com/prefix-dev/resolvo) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prefix-dev-resolvo).
- [PrismarineJS/bedrock-protocol](https://github.com/PrismarineJS/bedrock-protocol) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismarinejs-bedrock-protocol).
- [PrismarineJS/minecraft-data](https://github.com/PrismarineJS/minecraft-data) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismarinejs-minecraft-data).
- [PrismarineJS/mineflayer](https://github.com/PrismarineJS/mineflayer) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismarinejs-mineflayer).
- [PrismarineJS/node-minecraft-protocol](https://github.com/PrismarineJS/node-minecraft-protocol) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismarinejs-node-minecraft-protocol).
- [PrismLauncher/meta](https://github.com/PrismLauncher/meta) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismlauncher-meta).
- [PrismLauncher/meta-launcher](https://github.com/PrismLauncher/meta-launcher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismlauncher-meta-launcher).
- [PrismLauncher/PrismLauncher](https://github.com/PrismLauncher/PrismLauncher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#prismlauncher-prismlauncher).
- [pubgrub-rs/pubgrub](https://github.com/pubgrub-rs/pubgrub) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#pubgrub-rs-pubgrub).
- [Querz/mcaselector](https://github.com/Querz/mcaselector) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#querz-mcaselector).
- [quickwit-oss/tantivy](https://github.com/quickwit-oss/tantivy) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#quickwit-oss-tantivy).
- [QuiltMC/quilt-loader](https://github.com/QuiltMC/quilt-loader) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#quiltmc-quilt-loader).
- [QuiltMC/quilt-loom](https://github.com/QuiltMC/quilt-loom) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#quiltmc-quilt-loom).
- [QuiltMC/quilt-mappings](https://github.com/QuiltMC/quilt-mappings) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#quiltmc-quilt-mappings).
- [Railroad-Team/Railroad](https://github.com/Railroad-Team/Railroad) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#railroad-team-railroad).
- [RaphiMC/ImmediatelyFast](https://github.com/RaphiMC/ImmediatelyFast) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#raphimc-immediatelyfast).
- [raphw/byte-buddy](https://github.com/raphw/byte-buddy) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#raphw-byte-buddy).
- [RelativityMC/neo-loom](https://github.com/RelativityMC/neo-loom) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#relativitymc-neo-loom).
- [ReplayMod/preprocessor](https://github.com/ReplayMod/preprocessor) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#replaymod-preprocessor).
- [revapi/revapi](https://github.com/revapi/revapi) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#revapi-revapi).
- [RoaringBitmap/roaring-rs](https://github.com/RoaringBitmap/roaring-rs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#roaringbitmap-roaring-rs).
- [rust-minidump/minidump-writer](https://github.com/rust-minidump/minidump-writer) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#rust-minidump-minidump-writer).
- [rustls/rustls-platform-verifier](https://github.com/rustls/rustls-platform-verifier) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#rustls-rustls-platform-verifier).
- [rustsec/rustsec](https://github.com/rustsec/rustsec) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#rustsec-rustsec).
- [sfPlayer1/Matcher](https://github.com/sfPlayer1/Matcher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sfplayer1-matcher).
- [Sinytra/Connector](https://github.com/Sinytra/Connector) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-connector).
- [Sinytra/ConnectorExtras](https://github.com/Sinytra/ConnectorExtras) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-connectorextras).
- [Sinytra/ForgifiedFabricAPI](https://github.com/Sinytra/ForgifiedFabricAPI) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-forgifiedfabricapi).
- [Sinytra/ForgifiedFabricLoader](https://github.com/Sinytra/ForgifiedFabricLoader) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-forgifiedfabricloader).
- [Sinytra/Launchpad](https://github.com/Sinytra/Launchpad) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-launchpad).
- [Sinytra/MercuryMixin](https://github.com/Sinytra/MercuryMixin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-mercurymixin).
- [Sinytra/MixinTransmogrifier](https://github.com/Sinytra/MixinTransmogrifier) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sinytra-mixintransmogrifier).
- [siom79/japicmp](https://github.com/siom79/japicmp) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#siom79-japicmp).
- [soot-oss/SootUp](https://github.com/soot-oss/SootUp) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#soot-oss-sootup).
- [sourcefrog/cargo-mutants](https://github.com/sourcefrog/cargo-mutants) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sourcefrog-cargo-mutants).
- [SparkUniverse/architectury-loom](https://github.com/SparkUniverse/architectury-loom) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sparkuniverse-architectury-loom).
- [SparkUniverse/essential-gradle-toolkit](https://github.com/SparkUniverse/essential-gradle-toolkit) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#sparkuniverse-essential-gradle-toolkit).
- [SpongePowered/MercuryMixin](https://github.com/SpongePowered/MercuryMixin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#spongepowered-mercurymixin).
- [SpongePowered/Mixin](https://github.com/SpongePowered/Mixin) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#spongepowered-mixin).
- [SpoonLabs/gumtree-spoon-ast-diff](https://github.com/SpoonLabs/gumtree-spoon-ast-diff) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#spoonlabs-gumtree-spoon-ast-diff).
- [SpyglassMC/vanilla-mcdoc](https://github.com/SpyglassMC/vanilla-mcdoc) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#spyglassmc-vanilla-mcdoc).
- [taiki-e/cargo-llvm-cov](https://github.com/taiki-e/cargo-llvm-cov) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#taiki-e-cargo-llvm-cov).
- [Tencent-Hunyuan/Hunyuan3D-2.1](https://github.com/Tencent-Hunyuan/Hunyuan3D-2.1) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#tencent-hunyuan-hunyuan3d-2-1).
- [TencentARC/InstantMesh](https://github.com/TencentARC/InstantMesh) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#tencentarc-instantmesh).
- [TheIllusiveC4/Curios](https://github.com/TheIllusiveC4/Curios) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#theillusivec4-curios).
- [theorzr/portablemc](https://github.com/theorzr/portablemc) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#theorzr-portablemc).
- [TimStewartJ/TheMightyArchitectury](https://github.com/TimStewartJ/TheMightyArchitectury) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#timstewartj-themightyarchitectury).
- [tom5454/CustomPlayerModels](https://github.com/tom5454/CustomPlayerModels) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#tom5454-customplayermodels).
- [toxicity188/ArmorModel](https://github.com/toxicity188/ArmorModel) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#toxicity188-armormodel).
- [toxicity188/DynamicUV](https://github.com/toxicity188/DynamicUV) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#toxicity188-dynamicuv).
- [toxicity188/java-mesh](https://github.com/toxicity188/java-mesh) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#toxicity188-java-mesh).
- [tr7zw/EntityCulling](https://github.com/tr7zw/EntityCulling) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#tr7zw-entityculling).
- [Traben-0/Entity_Model_Features](https://github.com/Traben-0/Entity_Model_Features) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#traben-0-entity-model-features).
- [Traben-0/Entity_Texture_Features](https://github.com/Traben-0/Entity_Texture_Features) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#traben-0-entity-texture-features).
- [trigram-mrp/fractureiser](https://github.com/trigram-mrp/fractureiser) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#trigram-mrp-fractureiser).
- [tsantalis/RefactoringMiner](https://github.com/tsantalis/RefactoringMiner) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#tsantalis-refactoringminer).
- [tyler-builds/fx](https://github.com/tyler-builds/fx) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#tyler-builds-fx).
- [unimined/unimined](https://github.com/unimined/unimined) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#unimined-unimined).
- [unnamed/hephaestus-engine](https://github.com/unnamed/hephaestus-engine) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#unnamed-hephaestus-engine).
- [VAST-AI-Research/TripoSR](https://github.com/VAST-AI-Research/TripoSR) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#vast-ai-research-triposr).
- [VAST-AI-Research/UniRig](https://github.com/VAST-AI-Research/UniRig) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#vast-ai-research-unirig).
- [VazkiiMods/Patchouli](https://github.com/VazkiiMods/Patchouli) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#vazkiimods-patchouli).
- [vberlier/pytest-minecraft](https://github.com/vberlier/pytest-minecraft) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#vberlier-pytest-minecraft).
- [ViaVersion/Mappings](https://github.com/ViaVersion/Mappings) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#viaversion-mappings).
- [vorner/arc-swap](https://github.com/vorner/arc-swap) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#vorner-arc-swap).
- [Voxelum/x-minecraft-launcher](https://github.com/Voxelum/x-minecraft-launcher) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#voxelum-x-minecraft-launcher).
- [vrm-c/UniVRM](https://github.com/vrm-c/UniVRM) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#vrm-c-univrm).
- [wangfu91/usn-journal-rs](https://github.com/wangfu91/usn-journal-rs) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#wangfu91-usn-journal-rs).
- [wild-linker/wild](https://github.com/wild-linker/wild) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#wild-linker-wild).
- [wjakob/instant-meshes](https://github.com/wjakob/instant-meshes) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#wjakob-instant-meshes).
- [wvwwvwwv/scalable-concurrent-containers](https://github.com/wvwwvwwv/scalable-concurrent-containers) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#wvwwvwwv-scalable-concurrent-containers).
- [YoshiKuro-Modding/MinecraftJavatoBedrockPorter](https://github.com/YoshiKuro-Modding/MinecraftJavatoBedrockPorter) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#yoshikuro-modding-minecraftjavatobedrockporter).
- [ZerixNetwork/Bridger](https://github.com/ZerixNetwork/Bridger) - [specific cited locations](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index#zerixnetwork-bridger).

**[All original reference links](https://github.com/Herbertofury/Enderloom/wiki/Reference-Index)** / **[Conversion requirements](https://github.com/Herbertofury/Enderloom/wiki/Conversion)** / **[Adaptive mod contracts](https://github.com/Herbertofury/Enderloom/wiki/Knowledge-and-Compatibility)**
