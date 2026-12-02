# artifact_ref

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](./LICENSE)

A deterministic, content addressed reference to an A2A Task output.

    artifact_ref = "sha256:" + SHA-256(JCS({task_ref, output_hash, artifact_type, produced_at_ms}))

Recomputes offline with only RFC 8785 (JCS) and SHA-256. No JWS, no JWKS, no key infrastructure.

## Why

A2A produces Artifacts as task outputs, but nothing makes the output tamper-evident or binds it
to the task that produced it. artifact_ref closes that gap: it is the content address of exactly
which task ran and what it produced.

Composing onto task_ref (AlgoVoi-A2A-Task): the task_ref field pins the exact task delegation
bytes, so an artifact_ref transitively binds agent identity, task instruction, and output.

## Fields

| Field | Type | Description |
|---|---|---|
| `task_ref` | sha256: string | task_ref of the task that produced this artifact (task_ref_v1) |
| `output_hash` | sha256: string | SHA-256 of the raw artifact content bytes |
| `artifact_type` | string | one of: `TEXT` \| `FILE` \| `DATA` \| `ERROR` |
| `produced_at_ms` | integer | milliseconds since Unix epoch, must be > 0 |

## Construction

JCS (RFC 8785) sorts keys lexicographically before hashing, so the field order in the preimage
is always: `artifact_type`, `output_hash`, `produced_at_ms`, `task_ref`.

## Use

Python:

    from artifact_ref import artifact_ref
    ref = artifact_ref(task_ref, output_hash, artifact_type, produced_at_ms)

Node:

    import { artifactRef } from "./artifact_ref.mjs";
    const ref = artifactRef(taskRef, outputHash, artifactType, producedAtMs);

CLI:

    python cli.py <task_ref> <output_hash> <artifact_type> <produced_at_ms>

## Conformance

Vectors live in the algovoi-jcs-conformance-vectors corpus, set artifact_ref_v1: positives,
invariants (field reorder does not change output), and negatives (invalid artifact_type, changed
task_ref, changed output_hash, zero timestamp), verified byte for byte across independent Python
and Node runners.

## Composition

    card_ref  →  task_ref  →  artifact_ref

card_ref (AlgoVoi-A2A-Card) pins who the agent is. task_ref (AlgoVoi-A2A-Task) pins what they
were asked to do. artifact_ref pins what they produced. All three recompute offline from retained bytes.

## Open Licence for A2A Partners

artifact_ref carries an open licence for A2A partners.

### Under Apache 2.0 Licence

Implementers may adopt, implement, and build on it freely under Apache 2.0. Retain the NOTICE file and licence header in derivative works.

## Keystone (L2)

artifact_ref is an L1 content-addressed primitive. It composes into Keystone, AlgoVoi's open L2 layer, as the output element of a recomputable chain: card_ref (agent identity), then task_ref (the task), then artifact_ref (the output), each binding the prior by hash. Here artifact_ref records what the agent produced, binding the task.

Every element recomputes independently from retained bytes, so each one can be verified, or challenged, on its own rather than as one opaque record. Further elements (a quote, a settlement receipt, a compliance verdict) attach as additional Keystone steps without changing the existing refs. No lock-in: the L1 refs stand alone under Apache 2.0, and Keystone is the optional L2 that composes them.

## Licence

Apache 2.0. Copyright (c) 2026 AlgoVoi (chopmob-cloud).

## Related

<!-- related:begin -->
Part of the AlgoVoi **agents** category — [browse the agents category](https://github.com/chopmob-cloud?tab=repositories&q=topic%3Aagents).

- [`AlgoVoi-A2A-Task`](https://github.com/chopmob-cloud/AlgoVoi-A2A-Task): content-addressed refs for A2A task delegations
- [`AlgoVoi-A2A-Card`](https://github.com/chopmob-cloud/AlgoVoi-A2A-Card): content-addressed refs for A2A AgentCards
- [`algovoi-substrate`](https://github.com/chopmob-cloud/algovoi-substrate): the JCS (RFC 8785) canonicalisation substrate underneath
- [`algovoi-a2a-glink`](https://github.com/chopmob-cloud/algovoi-a2a-glink): AlgoVoi gibberlink + A2A reference
- [`algovoi-compliance-gate-a2a`](https://github.com/chopmob-cloud/algovoi-compliance-gate-a2a): Open, A2A-interoperable AlgoVoi Compliance Gate
- [`AlgoVoi-MCP-Server`](https://github.com/chopmob-cloud/AlgoVoi-MCP-Server): MCP server exposing AlgoVoi payment tools to Claude Desktop, Claude Code, Cursor and Windsurf — npm + PyPI
- [`algovoi-reference-agent`](https://github.com/chopmob-cloud/algovoi-reference-agent): Apache 2.0 reference implementation of an agent that emits an AlgoVoi settlement-attestation-v1 receipt for a Base…
<!-- related:end -->
