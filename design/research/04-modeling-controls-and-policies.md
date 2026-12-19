# 4. Modeling controls and policies

The formal ideas behind saying what must be true, who said it, and how it is proven, from logic through to today's compliance formats.

Items that come from functional or logic programming are marked **(FP/logic)**, given Sasha's stated leaning.

---

## Predicate (first-order) logic

**What it is.** Logic with objects, predicates ("Deployed(abc, 1.0.0)"), connectives (and, or, not, implies), and quantifiers ("for all", "there exists"). It can express almost any statement, but checking whether a statement follows from others is undecidable in general.
**Borrow.** The common base most control and query languages reduce to, and the precise meaning behind "a control states what must be true".
**Watch.** Full first-order logic is too powerful to check automatically. Every practical language restricts it; the question is which restriction fits.
**Audience fit.** Low in notation, high in idea. "For every release, there exists a passing test run" is how policy writers already talk.

## Prolog vs Datalog (FP/logic)

**What it is.** Both state facts and Horn clauses ("X if Y and Z"). Prolog is a full programming language: it allows compound terms and recursion that may never terminate, and its results depend on clause order. Datalog is a restricted subset with no function symbols, evaluated bottom-up, that always terminates with one well-defined answer.
**Borrow.** Datalog's guarantees (termination, order-independence, a single meaning) match "verification can be audited by a different tool": two implementations must reach the same answer.
**Watch.** Datalog alone lacks aggregates and has subtle rules for negation; extensions add these back at a cost (see group 5).
**Audience fit.** Low as written, but Datalog clauses read close to "if-then" sentences.

## Contracts and their proofs (design by contract, Hoare logic)

**What it is.** Hoare logic (1969) proves program steps with triples {P} S {Q}: if precondition P holds and step S runs, postcondition Q holds. Design by contract (Bertrand Meyer, Eiffel) puts preconditions, postconditions, and invariants into code.
**Borrow.** A process step as a contract: "given a built artifact (pre), when scanned (step), then a report exists that meets the control (post)". This is structurally the same as Given/When/Then, which links this topic to Gherkin.
**Watch.** Proofs need precise formal states, which a human-driven process does not have. The borrowable part is the shape, not the proof machinery.
**Audience fit.** Medium. Pre- and postconditions are an easy concept.

## Rego (Open Policy Agent) (FP/logic)

**What it is.** OPA's policy language, inspired by Datalog. Policies query JSON input and data and produce decisions. It is widely used for Kubernetes admission, API authorization, and infrastructure-as-code checks (e.g. Conftest).
**Borrow.** Proof that a Datalog-style language can reach mainstream use, and a large body of real policies to study.
**Bias.** Built for engineers and machine decisions (allow or deny), not for human-readable controls. Users often find its semantics surprising.
**Audience fit.** Low.
**Links.** [Rego docs](https://www.openpolicyagent.org/docs/latest/policy-language/)

## Cedar

**What it is.** A policy language from AWS (used in Amazon Verified Permissions), designed to be readable and *analyzable*: its semantics are formally specified and verified, and tools can prove properties such as "no policy permits X".
**Borrow.** Deliberately limited expressiveness in exchange for automated analysis. A model for keeping a language small enough to reason about.
**Bias.** Authorization (who may do what), which is the permission framing Provenance avoids.
**Audience fit.** Medium. It reads more like structured English than Rego does.
**Links.** [cedarpolicy.com](https://www.cedarpolicy.com)

## Authorization logics with "says" (ABLP, Binder, SecPAL) (FP/logic)

**What it is.** A family of logics where every statement is attributed: "Alice says P". ABLP (Abadi, Burrows, Lampson, Plotkin, 1993) introduced "says" and "speaks for". Binder (2002) and SecPAL (Microsoft Research, 2006) are Datalog-based languages built on it, so policies can reason over who said what.
**Borrow.** The closest formal match to "every claim and control has a source". "says" keeps a claim and its author together, and "speaks for" models delegation (a pipeline speaks for a team) without a permission system.
**Bias.** Research languages, mostly framed as access control.
**Audience fit.** Low as formal logic; the "X says Y" idea is very readable.
**Deep dive candidate.** Strong.

## Deontic logic

**What it is.** The logic of obligation (must), permission (may), and prohibition (must not), studied in philosophy and law. It has well-known paradoxes, such as obligations that apply only after another obligation was violated.
**Borrow.** Controls are mostly obligations. Deontic logic gives precise meaning to "must", "should", and "may", and shows the traps (such as conflicting obligations) before a language falls into them.
**Audience fit.** High in idea; legal and policy writers think in these terms.
**Links.** [Stanford Encyclopedia: Deontic Logic](https://plato.stanford.edu/entries/logic-deontic/)

## Defeasible logic and argumentation

**What it is.** Reasoning where conclusions can be withdrawn when new information arrives: a default ("tests must pass") can be defeated by a stronger statement ("director's waiver"). Argumentation frameworks (e.g. Dung, 1995) model which arguments attack and defeat others.
**Borrow.** A principled model for overrides, waivers, and exceptions, so that "a director signs off to release anyway" is part of the logic rather than a hack. Also a model for reconciling iterations.
**Watch.** Priorities between rules have to be stated somewhere.
**Audience fit.** High in idea; overrides are everyday policy language.
**Links.** [Stanford Encyclopedia: Defeasible Reasoning](https://plato.stanford.edu/entries/reasoning-defeasible/)

## Assurance cases (GSN, Claims-Arguments-Evidence)

**What it is.** Structured arguments that a system is acceptably safe or secure. Goal Structuring Notation (GSN) draws goals (claims), strategies (arguments), and solutions (evidence) as a tree. Claims-Arguments-Evidence (CAE) is a similar notation. Both are used in medical devices, rail, aviation, and nuclear; FDA has encouraged assurance cases for some devices.
**Borrow.** An established, regulator-accepted structure of claim, argument, and evidence, very close to the brief's control, attestation, and report. Worth checking whether Provenance is "a signed, growing assurance case".
**Bias.** Usually built top-down by a safety team, as a document or diagram, without signatures.
**Audience fit.** High. Written for safety engineers, assessors, and regulators.
**Deep dive candidate.** Strong.
**Links.** [GSN Community Standard](https://scsc.uk/gsn)

## OSCAL (NIST)

**What it is.** Open Security Controls Assessment Language: NIST's machine-readable formats (JSON, XML, YAML) for control *catalogs* (e.g. NIST SP 800-53), *profiles* (selecting and tailoring controls), *system security plans*, *assessment plans and results*, and *plans of action*. Used for FedRAMP.
**Borrow.** An existing, detailed model of controls, tailoring ("which controls apply", like the brief's "AWS microservice in the EU"), and evidence of assessment. It could be a source format Provenance reads, or a vocabulary check.
**Bias.** Large and document-centric, designed around federal compliance packages.
**Audience fit.** Medium. Compliance staff know the concepts; the formats are for tools.
**Deep dive candidate.** Strong.
**Links.** [NIST OSCAL](https://pages.nist.gov/OSCAL/)

## Legal and contract languages (Catala, LegalRuleML, Symboleo) (FP/logic)

**What it is.** Catala (Inria) is a functional language for translating legislation (e.g. tax law) into code line by line, next to the legal text, with default logic for exceptions. LegalRuleML is an OASIS XML standard for legal norms, including deontic operators and defeasibility. Symboleo is a specification language for legal contracts built on obligations and powers.
**Borrow.** Catala's literate style keeps the source text and its formal meaning side by side, which may suit policy writers. All three handle exceptions and obligations explicitly.
**Bias.** Built for lawyers working with programmers, not for lawyers alone.
**Audience fit.** Medium (Catala, by design) to low (LegalRuleML).
**Links.** [Catala](https://catala-lang.org)

## Formal specification (TLA+, Alloy)

**What it is.** Languages for modeling a system's design and checking properties automatically before building it. TLA+ (Leslie Lamport) focuses on behavior over time; Alloy (MIT) focuses on structures and relations, with a "small scope" checker that finds counterexamples.
**Borrow.** A way to check Provenance's own design later, e.g. "can two valid bundles ever conflict?". Alloy's relational style is close to how the glossary's concepts relate.
**Bias.** A design tool for engineers, not a user-facing language.
**Audience fit.** Low. Relevant to the Probe phase, not to users.
**Links.** [TLA+](https://lamport.azurewebsites.net/tla/tla.html), [Alloy](https://alloytools.org)
