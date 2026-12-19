# 2. Coordinating across artifacts and topics

How existing systems let one record point at another, so that a deployment of many artifacts can be traced as a whole.

---

## GUAC

**What it is.** "Graph for Understanding Artifact Composition" (OpenSSF). It ingests SBOMs, SLSA provenance, vulnerability data, and other attestations, and joins them into one graph you can query ("what depends on this package?", "which builds used this source?").
**Borrow.** Linking is done after the fact by matching identifiers across documents nobody coordinated. That matches "provenances relate loosely by referencing each other".
**Bias.** A running service with a database and a query API. Its node types are fixed to software supply-chain concepts.
**Audience fit.** Low.
**Links.** [GUAC README](https://raw.githubusercontent.com/guacsec/guac/main/README.md)

## in-toto subjects and resource descriptors

**What it is.** In an in-toto statement, *subject* lists what the claim is about. Each is a *ResourceDescriptor*: a name, a set of digests, and optionally a URI, media type, or download location. The same descriptor appears in predicates to point at inputs, outputs, and evidence.
**Borrow.** One small, reusable shape for "a pointer to a thing", by name, by digest, or both. That matches the brief's open question on naming subjects by convention.
**Bias.** Leans on digests; a thing with no stable bytes (a design decision, a meeting) fits awkwardly.
**Audience fit.** Low.
**Links.** [ResourceDescriptor spec](https://github.com/in-toto/attestation/blob/main/spec/v1/resource_descriptor.md)

## SPDX 3 and CycloneDX relationships

**What it is.** The two main SBOM standards. SPDX 3 is a graph of elements with typed *relationships* (contains, dependsOn, generates, hasEvidence, and so on) that can point into other SPDX documents. CycloneDX has components, dependencies, and external references, and has grown to cover attestations and formulation (how something was built).
**Borrow.** Typed relationships that cross document boundaries, and how each standard handles references to things defined elsewhere.
**Bias.** Big vocabularies, focused on software components and licensing.
**Audience fit.** Low to medium. Compliance staff do read SBOMs.
**Links.** [SPDX 3 spec](https://spdx.github.io/spdx-spec/v3.0.1/), [CycloneDX](https://cyclonedx.org/specification/overview/)

## OCI referrers

**What it is.** Container registries (OCI 1.1) let any artifact declare a *subject*: the digest of another artifact it refers to. The referrers API lists everything pointing at a given image: signatures, SBOMs, attestations. ORAS is a client for pushing such artifacts.
**Borrow.** Attaching evidence to a thing after it exists, without changing the thing. Discovery runs backwards, from the subject to everything about it.
**Bias.** Lives inside container registries.
**Audience fit.** Low.
**Links.** [OCI distribution spec](https://github.com/opencontainers/distribution-spec/blob/main/spec.md)

## Content addressing (multihash, CIDs, IPLD)

**What it is.** Naming data by a hash of its content. Multihash prefixes the hash with the algorithm used; a CID (content identifier) adds the encoding; IPLD is a data model where objects link to each other by CID, forming a hash-linked graph.
**Borrow.** Self-describing hashes let the hash algorithm change over time without breaking old links. Hash links make any graph tamper-evident by construction, as Git does.
**Bias.** Tied to the IPFS ecosystem in practice.
**Audience fit.** Low.
**Links.** [Multiformats](https://multiformats.io), [IPLD](https://ipld.io)

## Requirements traceability (traceability matrices, Doorstop, OpenFastTrace)

**What it is.** Regulated teams keep a *traceability matrix*: requirement to design to implementation to test to release, so that every requirement is covered and every test traces back. Commercial tools (Jama, Polarion, codebeamer) are common. Doorstop keeps requirements as text files in version control; OpenFastTrace traces tagged requirement IDs through documents and code.
**Borrow.** This is exactly the record Provenance wants to make trustworthy. These tools show which links auditors expect, and the text-based ones show traceability without a database.
**Bias.** Links are asserted by whoever edits the tool, not signed. Commercial tools are top-down and heavy.
**Audience fit.** High. This is daily work for regulatory and QA staff.
**Links.** [Doorstop](https://github.com/doorstop-dev/doorstop), [OpenFastTrace](https://github.com/itsallcode/openfasttrace)

## Linked data (RDF, named graphs)

**What it is.** RDF states facts as subject-predicate-object triples using global identifiers (IRIs). *Named graphs* group triples so a whole set of statements can itself be described, for example who said them and when.
**Borrow.** Global identifiers let separately published records refer to each other without coordination. Named graphs are a well-studied way to attach a source to a set of claims.
**Bias.** Heavy tooling and a reputation for complexity.
**Audience fit.** Low.
**Links.** [RDF 1.1 Concepts](https://www.w3.org/TR/rdf11-concepts/)

## Event sourcing and sagas

**What it is.** Event sourcing stores every change as an immutable event and derives current state by replaying events. A saga coordinates a long process across several independent services or streams, with compensating steps when something fails.
**Borrow.** "State is derived from an append-only history" fits Provenance well. Sagas show how to follow a multi-party process, including corrections, without one owner of the whole thing.
**Bias.** An application architecture pattern, not a record format.
**Audience fit.** Low to medium.
**Links.** [Event Sourcing (Fowler)](https://martinfowler.com/eaaDev/EventSourcing.html)

## Hash-addressed build graphs (Nix, Bazel)

**What it is.** Build systems where every output is identified by a hash of all its inputs (sources, tools, settings), recursively. The full graph of what produced what is known exactly.
**Borrow.** A precise, recursive model of "this came from those", and how to name an output by what made it.
**Bias.** Only applies to fully automated, reproducible builds. Human steps do not fit.
**Audience fit.** Low.
**Links.** [Nix derivations](https://nix.dev/manual/nix/stable/language/derivations)

## CRDTs (e.g. Automerge)

**What it is.** Conflict-free replicated data types: data structures that many people can edit independently and that always merge to the same result, with no coordinator. Automerge is a JSON-like CRDT that keeps full change history.
**Borrow.** A formal answer to "many authors, no central owner, still converge". Possibly a model for reconciliation, or a reason to keep conflicts visible instead of auto-merging them.
**Bias.** Automatic merging can hide disagreements that an audit record should show.
**Audience fit.** Low.
**Links.** [Automerge](https://automerge.org)
