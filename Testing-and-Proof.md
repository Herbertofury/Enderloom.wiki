# Native testing and control plane

[Home](https://github.com/Herbertofury/Enderloom/wiki/Home) / [Checklist](https://github.com/Herbertofury/Enderloom/wiki/Checklist) / [Architecture](https://github.com/Herbertofury/Enderloom/wiki/Architecture) / [Ecosystem](https://github.com/Herbertofury/Enderloom/wiki/Ecosystem) / [Source map](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)

> Cheap decisive checks during iteration; strongest required proof at certification.

### Deterministic test sandbox

[**TEST-01**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-01) - Clone/snapshot only into Enderloom-owned test space, never benchmark live saves; fingerprint full mods/config/world/scenario/Java/loader/hardware conditions.

### Scenario and GameTest compiler

[**TEST-02**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-02) - Unify declarative startup/idle/traversal/stress/soak/gameplay scenarios, setup/teardown/assertions, GameTest adapters and deterministic replay across supported targets.

### Runtime supervision and automation

[**TEST-03**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-03) - Control real client/dedicated/integrated/Bedrock processes, commands/RCON, readiness, isolated accounts where appropriate, cancellation and restart with exact process/build identity.

### Full CLI, JSON and MCP parity

[**TEST-04**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-04) - Expose every accepted domain command and job/evidence operation headlessly through the same service layer, structured events/errors/cancellation, recordable replay and CI integration.

### Artifact-bound native proof

[**TEST-05**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-05) - Bind native runs/logs/captures to exact hashes/target/dependencies; verify gameplay and persistence, not only build/menu/server-ready or a script named runtime.

### Compatibility and hostile fixtures

[**TEST-06**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-06) - Select full applicable ecosystem, provider-present/absent, platform, source/JAR, data/world, cross-loader/direction and false-success tests without sampling away required scope.

### Results and repeatability

[**TEST-07**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-07) - Keep baseline/candidate history, current/stale/confidence states, logs/profiles/screens and reproducible actions; targeted invalidation reuses only still-valid proof.

### Machine-verifiable release gates

[**TEST-08**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-08) - Fail on missing/skipped/stale/wrong-artifact evidence, no-op production paths, partial parity or unjustified demotion; a checklist tick alone cannot satisfy certification.

### Actions & Stuff 1.11.1 full cross-edition gameplay parity

[**TEST-09**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#test-09) - Use the complete authorized Actions & Stuff 1.11.1 census, native Bedrock/Java appearance/animation/behavior/gameplay proof, both conversion directions and round trips plus independent behavior fixtures; keep unsupported/unfinished cells explicit until implemented and verified. Acceptance: AB-T020–AB-T023 and AB-G001. Complete contract: docs/ENDERLOOM_UNIVERSAL_MINECRAFT_AB_STUDIO.md.

**[Every linked source clause](https://github.com/Herbertofury/Enderloom/wiki/Sources-TEST)** / **[Source manifest](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)**

## Detailed acceptance from your specifications

Every source task and binding clause has its own tracked entry, rather than disappearing into the heading above.

- [TEST-01 - Deterministic test sandbox](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-01-details): 386 source details.
- [TEST-02 - Scenario and GameTest compiler](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-02-details): 94 source details.
- [TEST-03 - Runtime supervision and automation](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-03-details): 146 source details.
- [TEST-04 - Full CLI, JSON and MCP parity](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-04-details): 243 source details.
- [TEST-05 - Artifact-bound native proof](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-05-details): 61 source details.
- [TEST-06 - Compatibility and hostile fixtures](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-06-details): 22 source details.
- [TEST-07 - Results and repeatability](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-07-details): 13 source details.
- [TEST-08 - Machine-verifiable release gates](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-08-details): 10 source details.
- [TEST-09 - Actions & Stuff 1.11.1 full cross-edition gameplay parity](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-TEST#test-09-details): 22 source details.
