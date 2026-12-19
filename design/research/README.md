# Research notes

Survey-phase research for Provenance. The list of what to study was agreed in the [Survey phase research list](https://claude.ai/artifact/63gjrHYep5hhG7ZTopmNvg) doc on 2026-12-19.

These are **brief summaries** of all 74 items, one file per topic group, to prune from. Items picked for a deep dive get their own note in this folder later. Nothing here is a decision; each item is studied for what to borrow and what bias it carries.

Each summary covers what the item is, what Provenance could borrow, its bias, and how approachable it is for **policy writers and testers**, the primary audience. Summaries were written from background knowledge. Items whose status changes over time (RFC numbers, regulation dates) were checked on 2026-12-19, with sources linked. Every claim should be rechecked in a deep dive before relying on it.

| File | Topic | Items |
| --- | --- | --- |
| [01-chain-of-custody.md](01-chain-of-custody.md) | Chain of custody for a growing, shared pool | 11 |
| [02-coordinating-across-artifacts.md](02-coordinating-across-artifacts.md) | Coordinating across artifacts and topics | 10 |
| [03-envelopes-and-signatures.md](03-envelopes-and-signatures.md) | Envelopes and signatures | 11 |
| [04-modeling-controls-and-policies.md](04-modeling-controls-and-policies.md) | Modeling controls and policies | 12 |
| [05-datalog-implementations.md](05-datalog-implementations.md) | Datalog implementations and their syntax trees | 11 |
| [06-gherkin-and-alternatives.md](06-gherkin-and-alternatives.md) | Gherkin, extending it, and alternatives | 10 |
| [07-regulated-processes.md](07-regulated-processes.md) | Regulated processes and what auditors expect | 9 |

## Suggested deep dives

These stood out as closest to the brief. They are suggestions to prune from, not a ranking.

1. **Biscuit tokens** (group 5): a root key, append-only signed blocks from different parties, and Datalog over all of them. The closest existing match to the brief's shape.
2. **Authorization logics with "says"** (group 4): the formal version of "every claim has a source", plus "speaks for" for delegation.
3. **Assurance cases (GSN, CAE)** (group 4): the regulator-accepted structure of claim, argument, and evidence.
4. **Extending Gherkin** (group 6): how far custom parameter types, tags, and data tables go before the grammar needs to change.
5. **SBVR Structured English** (group 6): plain-language controls with exact meaning, including "obligatory" and "permitted".
6. **OSCAL** (group 4): an existing model of controls, tailoring, and assessment evidence.
7. **Datomic's data model** (group 5): accumulate-only facts with transactions as first-class, attributable entities.
8. **FDA 21 CFR Part 11** (group 7): whether a key-based signature would satisfy an FDA auditor.
9. **TUF root and key rotation** (group 3): mechanics for the brief's open questions on root hand-offs and compromised keys.
10. **Cryptography basics** (group 3): Sasha's study topic, including what a leaked public key does and does not allow.
