# 1. Chain of custody for a growing, shared pool

How existing systems record who added what, in order, when many people contribute to one pool over time.

Each entry has a brief summary, what Provenance could borrow, what bias it carries, and how approachable it is for policy writers and testers (the primary audience). These are Survey-phase summaries to prune from, not deep dives.

---

## in-toto attestations

**What it is.** A framework for software supply-chain metadata. An attestation has layers: a *predicate* (typed claim content, e.g. SLSA provenance or test results), a *statement* that binds the predicate to *subjects* (artifacts by digest), an *envelope* (DSSE) that signs it, and a *bundle* that groups attestations. Older in-toto also had *layouts*: a project owner's signed plan of the steps and who may perform them.
**Borrow.** The clean split between "what is claimed" (predicate), "about what" (subject), and "who signed" (envelope). Predicate types are open-ended, so anyone can add a new kind of claim.
**Bias.** Built for build pipelines and engineers. Layouts are top-down: the owner defines the steps up front, which is the opposite of Provenance's organic contribution. Subjects are assumed to be digests.
**Audience fit.** Low. JSON written for machines.
**Links.** [Attestation spec](https://github.com/in-toto/attestation/blob/main/spec/README.md)

## SLSA

**What it is.** "Supply-chain Levels for Software Artifacts": a graded set of requirements (levels) for how builds are produced, plus a provenance predicate format for in-toto.
**Borrow.** Graded levels as a way to say "how much assurance" without all-or-nothing. A worked example of turning practices into checkable requirements.
**Bias.** Bakes in a specific process model (source, build, and a trusted builder). Assurance comes from the builder platform, not from people attesting.
**Audience fit.** Medium. The level descriptions are readable prose; the provenance format is not.
**Links.** [slsa.dev](https://slsa.dev)

## SCITT (RFC 9943)

**What it is.** IETF architecture for "Supply Chain Integrity, Transparency, and Trust". Issuers create *signed statements* (COSE-signed, about anything), register them with a *transparency service* that appends them to a verifiable log, and receive a *receipt* proving inclusion. Published as RFC 9943 in 2026.
**Borrow.** Content-agnostic: it never interprets the statement. Receipts let a third party verify a statement was registered without trusting the issuer's word. Strong fit with "independent verification".
**Bias.** Assumes a transparency service, which is a running service and an operator to trust. Provenance's non-goals rule out being a server.
**Audience fit.** Low. A protocol spec.
**Links.** [RFC 9943](https://www.rfc-editor.org/rfc/rfc9943.txt)

## Sigstore and Rekor

**What it is.** Sigstore is a public signing ecosystem: Fulcio issues short-lived certificates tied to an identity (e.g. an OIDC login), Rekor is an append-only transparency log of signing events, and Cosign is the client.
**Borrow.** Rekor's model of a public, append-only, auditable log with inclusion proofs. Its "bundle" format packs signature, certificate, and log proof together for offline verification.
**Bias.** Strongly tied to identity providers and public infrastructure, i.e. a form of PKI, which Provenance rules out.
**Audience fit.** Low.
**Links.** [sigstore.dev](https://www.sigstore.dev)

## W3C PROV

**What it is.** A W3C family of specs (2013) for describing provenance in general: *entities* (things), *activities* (what happened), and *agents* (who is responsible), with relations such as wasGeneratedBy, used, wasAttributedTo, and actedOnBehalfOf.
**Borrow.** A neutral, well-reviewed vocabulary that is not about software. "actedOnBehalfOf" models delegation (a pipeline acting for a team). Good source for glossary terms.
**Bias.** Describes provenance; does not sign or prove it. Tends toward RDF and ontology tooling.
**Audience fit.** Medium. The concepts are plain; the serializations are not.
**Links.** [PROV overview](https://www.w3.org/TR/prov-overview/)

## Certificate Transparency (RFC 9162)

**What it is.** Public append-only logs of TLS certificates, built as Merkle trees. Logs give *inclusion proofs* (this entry is in the log) and *consistency proofs* (the log only grew, nothing was rewritten). Monitors and auditors watch logs independently.
**Borrow.** The core tamper-evidence technique: a Merkle tree over an append-only sequence, so anyone can check that history was not rewritten without trusting the log keeper.
**Bias.** Assumes a log operator and a gossip/monitor ecosystem. Single global ordering.
**Audience fit.** Low, but the idea explains well with a diagram.
**Links.** [RFC 9162](https://www.rfc-editor.org/rfc/rfc9162)

## Keybase sigchains

**What it is.** Each Keybase user had a *sigchain*: an append-only chain of signed statements ("I added this device", "I own this Twitter account", "I revoked this key"), each linking to the hash of the previous one. Chains were also anchored into a global Merkle tree.
**Borrow.** A per-actor, append-only history of self-claims, including key rotation and revocation, verifiable by anyone. Very close to "who did what" with no permission system.
**Bias.** One chain per person, centered on identity rather than on a body of work.
**Audience fit.** Low as a spec; the concept is easy to explain.
**Links.** [Keybase teams and signature chains](https://book.keybase.io/docs/teams/details)

## Per-author append-only logs (Secure Scuttlebutt, Hypercore)

**What it is.** Peer-to-peer systems where each author keeps their own signed, append-only feed. A shared view (a conversation, a dataset) is built by reading and merging many feeds. No central server.
**Borrow.** Contribution without coordination: each actor only ever appends to their own log, and the "pool" is the union. Maps to "bundles stitch together and grow".
**Bias.** Built for social apps and replication. Merging and ordering across feeds is left to the application.
**Audience fit.** Low.
**Links.** [Scuttlebutt protocol guide](https://ssbc.github.io/scuttlebutt-protocol-guide/), [Hypercore](https://docs.pears.com/building-blocks/hypercore)

## Digital evidence handling (ISO/IEC 27037, NIST SP 800-86)

**What it is.** Forensics guidance for identifying, collecting, acquiring, and preserving digital evidence. Chain-of-custody forms record every hand-off: who held it, when, why, and its hash at each step.
**Borrow.** The original meaning of "chain of custody". The hand-off record (who, when, why, condition) is a tested template, and courts' standards for admissibility show what "trustworthy" means to outsiders.
**Bias.** Assumes one item moving between custodians, not many people adding to a pool.
**Audience fit.** High. Written for investigators and lawyers, not engineers.
**Links.** [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final)

## Wiki and open-map edit histories (Wikipedia, OpenStreetMap)

**What it is.** Large pools built by many contributors. Every edit is a revision with author, time, and comment; anyone can revert; talk pages and changesets carry the discussion behind changes.
**Borrow.** Organic contribution at scale, with reconciliation as the normal path (edit, dispute, revert, converge). A strong model for "reconcile iterations toward a good state".
**Bias.** Attribution is by account, not signature, and history can be administratively hidden. No tamper evidence.
**Audience fit.** High. Most people already understand revision history.
**Links.** [OpenStreetMap changesets](https://wiki.openstreetmap.org/wiki/Changeset)

## Distributed ledgers, as a contrast

**What it is.** Blockchains and permissioned ledgers (e.g. Hyperledger Fabric) give a shared append-only record whose order is agreed by consensus among parties who do not trust each other.
**Borrow.** Mostly a contrast: it clarifies what consensus adds (one agreed order, no single operator) over plain tamper evidence (detecting rewrites).
**Bias.** Heavy infrastructure and operating cost, global ordering, and a strong technology opinion. Provenance likely needs tamper evidence, not consensus; this note should confirm or reject that.
**Audience fit.** Low, and the word carries baggage with many audiences.
