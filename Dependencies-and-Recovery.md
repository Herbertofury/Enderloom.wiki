# Dependencies and shared operations

[Home](https://github.com/Herbertofury/Enderloom/wiki/Home) / [Checklist](https://github.com/Herbertofury/Enderloom/wiki/Checklist) / [Architecture](https://github.com/Herbertofury/Enderloom/wiki/Architecture) / [Ecosystem](https://github.com/Herbertofury/Enderloom/wiki/Ecosystem) / [Source map](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)

> The app finds the requirements and resumes the original job.

### Full dependency closure

[**DEP-01**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-01) - Resolve source/target/transitive/nested/build/runtime/client/server and optional dependencies together, preserving ranges, provider identity, hashes and semantic target-side equivalents.

### Automatic safe acquisition

[**DEP-02**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-02) - Fetch ordinary compatible requirements through authorized routes, verify complete bytes, resume interrupted downloads and original jobs; explain provider challenges without bypassing them.

### Conflict and change-impact graph

[**DEP-03**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-03) - Explain diamonds/cycles/conflicts, dependents, world/config/benchmark impact and why a component is installed; no arbitrary replacement, constraint relaxation or silent dependency deletion.

### Managed immutable toolchains

[**DEP-04**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-04) - Provision versioned JDKs/Gradle/loaders/tools, single-flight shared downloads and fingerprints, isolate tool versus game runtimes and reuse verified offline cache without developer-global assumptions.

### Canonical identity and action registry

[**DEP-05**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-05) - GUI/CLI/MCP/agents share stable project/artifact/instance/provider identities and typed operations, with no private bypass or duplicate resolver/state owner.

### Staged transactions and concurrent safety

[**DEP-06**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-06) - Use immutable inputs, owned staging, revision/hash guards, atomic promotion, scoped rollback and late-worker rejection; preserve external files and concurrent Codex/user edits.

### Durable jobs and cancellation

[**DEP-07**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-07) - Persist operation/process identities, completed-stage fingerprints, logs, retries and exact next action across restart; cancel only owned work and never promote partial outputs.

### Adapter proof and truthful failures

[**DEP-08**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-08) - Probe actual CLI/library contracts and pair-specific fixtures; reject exit-zero/no-output/stale/malformed reports, distinguish unknown from absent and route failed backends to real recovery.

### A/B transfer queues and restart recovery

[**DEP-09**](https://github.com/Herbertofury/Enderloom/wiki/Checklist#dep-09) - Durable concurrent transfer queues preserve playable testing, truthful progress/errors, undo/retry/rollback, restart now/after-batch/later, safe test-state restoration and protection from stale jobs. Acceptance: AB-T009–AB-T012. Complete contract: docs/ENDERLOOM_UNIVERSAL_MINECRAFT_AB_STUDIO.md.

**[Every linked source clause](https://github.com/Herbertofury/Enderloom/wiki/Sources-DEP)** / **[Source manifest](https://github.com/Herbertofury/Enderloom/wiki/Source-Map)**

## A download or build failure must not lose the job

```mermaid
sequenceDiagram
    actor User
    participant Studio
    participant Resolver
    participant Worker
    participant Proof
    User->>Studio: Convert selected project
    Studio->>Resolver: Resolve exact transitive target requirements
    Resolver-->>Studio: Reuse verified files or acquire missing requirements
    Studio->>Worker: Stage immutable inputs and execute
    Worker-->>Studio: Structured progress or causal failure
    Studio->>Worker: Apply reusable fix and resume valid stages
    Worker->>Proof: Exact candidate and source census
    Proof-->>Studio: Artifact-bound result
    Studio-->>User: Play Test, Install, View Changes or real next action
```

**QoL connections:** duplicate clicks attach to the same job; a lost connection preserves the selected dependency and continues after legitimate reconnect; changed source invalidates only dependent results; a crash leaves the original project and world untouched. These are connected scenarios for existing requirements, not new permission to bypass access controls or silently change intent.

## Detailed acceptance from your specifications

Every source task and binding clause has its own tracked entry, rather than disappearing into the heading above.

- [DEP-01 - Full dependency closure](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-01-details): 74 source details.
- [DEP-02 - Automatic safe acquisition](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-02-details): 1 source details.
- [DEP-03 - Conflict and change-impact graph](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-03-details): 94 source details.
- [DEP-04 - Managed immutable toolchains](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-04-details): 12 source details.
- [DEP-05 - Canonical identity and action registry](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-05-details): 104 source details.
- [DEP-06 - Staged transactions and concurrent safety](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-06-details): 13 source details.
- [DEP-07 - Durable jobs and cancellation](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-07-details): 52 source details.
- [DEP-08 - Adapter proof and truthful failures](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-08-details): 10 source details.
- [DEP-09 - A/B transfer queues and restart recovery](https://github.com/Herbertofury/Enderloom/wiki/Acceptance-DEP#dep-09-details): 58 source details.
