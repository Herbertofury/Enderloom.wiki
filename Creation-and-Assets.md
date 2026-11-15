# Authoring and real assets

[Home](https://github.com/Herbertofury/Enderloom/wiki/Home) / [Checklist](https://github.com/Herbertofury/Enderloom/wiki/Checklist) / [Architecture](https://github.com/Herbertofury/Enderloom/wiki/Architecture) / [Ecosystem](https://github.com/Herbertofury/Enderloom/wiki/Ecosystem) / [Source map](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)

> Visual creation and expert code operate on the same editable project.

### Arbitrary native mod creation

[**MAKE-01**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-01) - Create blank, starter or imported projects with functioning content, stable identity, build/test setup and source escape hatches; templates and block/item examples are not the ceiling.

### Safe visual and code round-tripping

[**MAKE-02**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-02) - Visual properties, source editor, language tooling and semantic representation stay connected; user code/unknown syntax remains recoverable without silently losing build or conversion behavior.

### Items, blocks and equipment editors

[**MAKE-03**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-03) - Author materials, states, tools, armor, equipment and inventories with target-aware properties, references and in-game proof.

### Entities, bosses and gameplay graphs

[**MAKE-04**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-04) - Author entities, AI/events/procedures, interaction, combat, progression and custom systems with meaningful behavior and network/persistence validation, not empty registrations.

### Recipes, loot, tags and data editing

[**MAKE-05**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-05) - Use visual recipes and structured validated data editors, reference navigation, error repair, target schemas and deterministic datagen without dropping unknown fields.

### World, biome, structure and dimension authoring

[**MAKE-06**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-06) - Preview and edit world content with source-linked generation rules, safe native testing and full worldgen/structure/dimension semantics.

### Model, UV and texture fidelity

[**MAKE-07**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-07) - Support relevant model codecs, cubes/planes/meshes, hierarchy, pivots/locators, per-face rotated/flipped UVs, texture layers and pixel-correct editing without geometric simplification.

### Animation, Molang, effects and audio

[**MAKE-08**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-08) - Timeline/scrubbing, easing/interpolation, expressions/scopes, locators, sounds/particles/custom tracks and real audio playback preserve behavior, timing and thread isolation.

### Reference and concept reconstruction

[**MAKE-09**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-09) - Lawfully ingest images/GIFs/models/server resources, distinguish observed/inferred/authored facts, reconstruct from multiple views/times, preserve intended Minecraft style and verify native visuals.

### Compound content and ecosystem integration

[**MAKE-10**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-10) - Build interacting content families with version-specific integrations, edit/play/rebuild and convert them; a decorative block or asset pack alone is not a complete created mod.

### Real preview and native comparison

[**MAKE-11**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-11) - Viewport orbit/pan/zoom, orthographic/perspective, texture/UV/material inspection and native captures use actual project assets; clearly separate preview approximations from native runtime proof.

### Selective semantic and asset A/B comparison

[**MAKE-12**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#make-12) - Compare code, textures, models, animations, sounds, recipes, all assets and dependencies with exhaustive changes/unknowns; source-linked previews and selective reversible transfers preserve unrelated content. Acceptance: AB-T017–AB-T019. Complete contract: docs/ENDERLOOM_UNIVERSAL_MINECRAFT_AB_STUDIO.md.

**[Every linked source clause](https://github.com/Herbertofury/Enderloom/wiki/Sources-MAKE)** / **[Source manifest](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)**

## Detailed acceptance from your specifications

Every source task and binding clause has its own tracked entry, rather than disappearing into the heading above.

- [MAKE-01 - Arbitrary native mod creation](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-01-details): 69 source details.
- [MAKE-02 - Safe visual and code round-tripping](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-02-details): 41 source details.
- [MAKE-03 - Items, blocks and equipment editors](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-03-details): 4 source details.
- [MAKE-04 - Entities, bosses and gameplay graphs](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-04-details): 12 source details.
- [MAKE-05 - Recipes, loot, tags and data editing](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-05-details): 14 source details.
- [MAKE-06 - World, biome, structure and dimension authoring](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-06-details): 49 source details.
- [MAKE-07 - Model, UV and texture fidelity](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-07-details): 135 source details.
- [MAKE-08 - Animation, Molang, effects and audio](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-08-details): 19 source details.
- [MAKE-09 - Reference and concept reconstruction](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-09-details): 48 source details.
- [MAKE-10 - Compound content and ecosystem integration](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-10-details): 27 source details.
- [MAKE-11 - Real preview and native comparison](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-11-details): 20 source details.
- [MAKE-12 - Selective semantic and asset A/B comparison](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-MAKE#make-12-details): 34 source details.
