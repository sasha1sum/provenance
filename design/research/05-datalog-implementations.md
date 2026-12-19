# 5. Datalog implementations and their syntax trees

What real Datalog engines look like inside: their grammar and AST, which extensions they add, and how they store facts over time.

Most items here are from logic or functional programming. Note that several are written in or embedded in functional languages (DataScript in Clojure, Datomic and XTDB from the Clojure world, Crepe and Ascent as Rust macros).

---

## Datalog grammar and AST

**What it is.** The core grammar is tiny:
- a *program* is a set of *clauses*;
- a *clause* is a *head atom* and an optional *body* of atoms: `ancestor(X, Z) :- parent(X, Y), ancestor(Y, Z).`;
- a *fact* is a clause with no body: `parent(alice, bob).`;
- an *atom* is a predicate name applied to *terms*, which are constants or variables.

Common extensions, each with a cost:
- *stratified negation*: `not p(X)` is allowed only if p does not depend on the clause recursively;
- *aggregates* (count, sum, min), which also need stratification;
- *built-ins and comparisons*;
- *function symbols or value construction*, which can break the guarantee of termination.

**Borrow.** An AST this small is easy for an independent tool to reimplement, which serves the "audit with a different tool" goal. It is also a candidate core that a readable surface language could compile to.
**Audience fit.** Low as written. The point is what sits underneath, not what users see.
**Links.** [Foundations of Databases, ch. 12–15](http://webdam.inria.fr/Alice/)

## Soufflé

**What it is.** A Datalog engine that compiles programs to parallel C++. It is used for static program analysis (e.g. the Doop points-to analysis for Java) and network analysis. It adds types, components (modules), aggregates, records, and an "eqrel" for equivalence relations.
**Borrow.** Proof that Datalog scales to very large fact sets. Its type system and components show how to organize big programs. It can also emit proof trees explaining why a fact was derived.
**Bias.** Batch-oriented: load facts, run, read results. Engineer-facing.
**Audience fit.** Low. But "explain why" proof trees could be valuable for auditors.
**Links.** [souffle-lang.github.io](https://souffle-lang.github.io)

## Datomic

**What it is.** A database (Rich Hickey, Cognitect, now Nubank) that stores immutable *datoms*: entity, attribute, value, transaction, and whether it was added or retracted. Nothing is overwritten. You can query the database "as of" any past time. Queries use a Datalog dialect written as Clojure data. Datomic binaries have been free to use since 2023.
**Borrow.** An accumulate-only fact store with full history is very close to Provenance's record. Transactions are first-class entities that can carry metadata, such as who made a change and why. Queries are data, not strings.
**Bias.** A running database product, JVM based.
**Audience fit.** Low.
**Deep dive candidate.** Strong, for the data model.
**Links.** [Datomic docs](https://docs.datomic.com)

## XTDB

**What it is.** An open-source database (JUXT) with *bitemporal* records. Every fact has *valid time* (when it was true in the world) and *system time* (when it was recorded). It started with Datalog queries; version 2 is SQL-first but keeps a Datalog-inspired query language (XTQL).
**Borrow.** Bitemporality fits regulated records directly: "what did we know on the release date?" versus "what was actually true then?". Corrections are new facts, not edits.
**Bias.** A running database.
**Audience fit.** Low, though the bitemporal idea explains easily.
**Links.** [xtdb.com](https://xtdb.com)

## DataScript

**What it is.** An open-source, in-memory database in Clojure and ClojureScript that copies Datomic's data model and Datalog query language. It is small enough to read in full.
**Borrow.** A readable reference implementation of the Datomic model: how datoms, indexes, and the query engine fit together in a few thousand lines.
**Bias.** In-memory, with no history by default.
**Audience fit.** Low. A study resource.
**Links.** [DataScript](https://github.com/tonsky/datascript)

## Biscuit tokens

**What it is.** An authorization token format (Eclipse Foundation, originally Clever Cloud). A token is a chain of *blocks*. The first is signed by a root key; anyone holding the token can *append* a block that adds facts or checks and signs it, but cannot remove earlier blocks. The verifier runs a Datalog program over all facts in the chain. Third-party blocks let another party sign a block with its own key.
**Borrow.** Closest existing match to the brief: a root key, append-only signed blocks added by different parties, and Datalog evaluated over everything. Its handling of which block's facts are trusted, and its Datalog dialect, are worth studying closely.
**Bias.** Designed for short-lived access tokens (permission), not long-lived records of work.
**Audience fit.** Low.
**Deep dive candidate.** Strong.
**Links.** [Biscuit (Rust)](https://github.com/eclipse-biscuit/biscuit-rust)

## Mangle (Google)

**What it is.** An open-source language for deductive database programming. It extends Datalog with aggregation, function calls, and optional type-checking, and is aimed at combining data from many sources, including security and software supply-chain questions. It is distributed as an embeddable Go library.
**Borrow.** A modern, minimal Datalog extension designed with supply-chain data in mind. A good comparison point for which extensions are worth having.
**Audience fit.** Low.
**Links.** [google/mangle](https://github.com/google/mangle)

## CodeQL

**What it is.** GitHub's code analysis engine. Source code is extracted into a relational database, and analyses are written in QL, an object-oriented Datalog-family language.
**Borrow.** Shows how Datalog can be given a friendlier, class-based surface while keeping its semantics underneath, and how a large community library of queries is organized.
**Bias.** Tied to code analysis and to GitHub's licensing.
**Audience fit.** Low.
**Links.** [CodeQL docs](https://codeql.github.com/docs/)

## Embeddable engines (Differential Datalog, Crepe, Ascent, Datafrog)

**What it is.** Libraries that run Datalog inside a host program. Differential Datalog (VMware, now archived) updates results incrementally as facts are added or removed. Crepe and Ascent are Rust macros that compile Datalog at build time. Datafrog is a minimal Rust engine used inside the Rust compiler's borrow checker work.
**Borrow.** Incremental evaluation fits a record that grows one bundle at a time. These also show how small a working engine can be.
**Bias.** Engineer-facing and language-specific.
**Audience fit.** Low.
**Links.** [Ascent](https://github.com/s-arash/ascent), [Datafrog](https://github.com/rust-lang/datafrog)

## Other Datalog databases (CozoDB, Logica, LogiQL)

**What it is.** CozoDB is an embeddable database queried in a Datalog dialect (CozoScript), with time travel. Logica (Google) compiles a Datalog-like language to SQL. LogiQL was LogicBlox's Datalog for enterprise applications; the company is gone but its papers remain.
**Borrow.** A spread of syntax choices for the same semantics, useful when designing a readable surface. Logica shows the "compile to something people already run" approach.
**Audience fit.** Low.
**Links.** [CozoDB](https://github.com/cozodb/cozo), [Logica](https://logica.dev)

## Foundations of Databases (Abiteboul, Hull, Vianu)

**What it is.** The standard textbook (1995) on database theory, including Datalog's semantics, negation, and complexity. Free online.
**Borrow.** The reference to settle precise questions, e.g. what a given negation rule means or what a given extension costs.
**Audience fit.** Low. A reference.
**Links.** [Free online edition](http://webdam.inria.fr/Alice/)
