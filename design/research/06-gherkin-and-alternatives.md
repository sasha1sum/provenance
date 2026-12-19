# 6. Gherkin, extending it, and alternatives

How far structured plain language can go before it turns into code, and how others have stretched or replaced Gherkin. The primary audience, policy writers and testers, makes this group central.

---

## Gherkin language and its parser AST

**What it is.** The language of Cucumber and BDD. A `.feature` file has a *Feature* with *Scenarios*, each a list of *steps* starting with Given, When, Then, And, or But. Only these keywords and the structure are fixed; step text is free prose that teams bind to code with step definitions. It has keyword translations for 70+ spoken languages. The official parser turns a file into a *GherkinDocument* AST (Feature, Background, Rule, Scenario, Step, DataTable, DocString, Tags, Comments) and then into "pickles", flattened, executable scenarios.
**Borrow.** Already readable by testers and policy writers. A small fixed grammar with free text in the steps means the meaning lives in the step vocabulary, which Provenance would have to define. The AST and pickles are a ready-made, well-specified structure.
**Bias.** Step text has no formal meaning without code behind it. "Given a Deployment of ABC, 1.0.0, us-east-1" means nothing until something binds it, so the binding layer is where precision has to come from.
**Audience fit.** High.
**Links.** [Gherkin reference](https://cucumber.io/docs/gherkin/reference/), [Gherkin parser](https://github.com/cucumber/gherkin)

## Ways Gherkin is extended

**What it is.** Built-in extension points:
- *Rule* groups scenarios under one business rule;
- *Scenario Outline* with *Examples* runs a template over a table of values;
- *Data tables* and *doc strings* attach structured data or long text to a step;
- *Tags* (`@release`) categorize and filter;
- *Cucumber Expressions* match step text with typed placeholders (`a deployment of {string}`), and *custom parameter types* add domain types (`{version}`, `{region}`).

**Borrow.** Custom parameter types are a direct way to give step text typed, checkable meaning without changing the grammar. Tags could carry phase of work or control IDs. Data tables could hold claim fields.
**Watch.** How far these go before a fork of the grammar is needed. That is the key question for a deep dive.
**Audience fit.** High.
**Deep dive candidate.** Strong.
**Links.** [Cucumber Expressions](https://github.com/cucumber/cucumber-expressions)

## Readable rule languages compared (Gherkin, Rego, Cedar)

**What it is.** The comparison already in the design plan. Gherkin is most readable and least precise. Rego is precise and engineer-only. Cedar sits between, with formal analysis.
**Borrow.** A shared set of example controls, written in all three, would make the trade-off concrete. The same examples could test each alternative in this group.
**Audience fit.** The point of the comparison.

## Specification by Example (Gojko Adzic)

**What it is.** The practice behind BDD (book, 2011): business people, testers, and developers agree on concrete examples, and those examples become the specification and the tests ("living documentation").
**Borrow.** The collaboration model fits Provenance's audience: policy writers and testers agreeing on concrete examples of a control being met. Organic and example-driven rather than top-down.
**Bias.** Assumes the examples are executed against software. In Provenance they would be checked against a record of attestations instead.
**Audience fit.** High.

## EARS (Easy Approach to Requirements Syntax)

**What it is.** A small set of sentence templates for requirements, developed at Rolls-Royce (Mavin et al., 2009), used in aerospace, automotive, and medical work:
- Ubiquitous: "The system shall…";
- Event-driven: "When <trigger>, the system shall…";
- State-driven: "While <state>, the system shall…";
- Unwanted behavior: "If <condition>, then the system shall…";
- Optional feature: "Where <feature>, the system shall…".

**Borrow.** Proof that five fixed sentence patterns are enough for most requirements and that regulated teams will adopt them. "While <phase of work>…" could map to the brief's phase-of-work idea.
**Bias.** Describes system behavior, not process evidence.
**Audience fit.** High.
**Links.** [EARS (Alistair Mavin)](https://alistairmavin.com/ears/)

## Gauge

**What it is.** A test automation tool (originally from ThoughtWorks) whose specifications are plain Markdown: headings for specs and scenarios, bullet points for steps, Markdown tables for data.
**Borrow.** Shows that a familiar format like Markdown can replace a custom grammar, and still be readable and renderable anywhere.
**Bias.** Less structure than Gherkin, so less to check.
**Audience fit.** High.
**Links.** [gauge.org](https://gauge.org)

## Concordion and FitNesse

**What it is.** Executable specification tools. FitNesse is a wiki where tables in pages are run as tests. Concordion instruments ordinary HTML or Markdown documents, so plain prose with marked-up examples becomes a test, and the rendered page shows passes and failures inline.
**Borrow.** The document stays a document. Concordion's approach, prose with only the checkable parts marked, may suit policy writers better than a step grammar, and its rendered output is a natural "evidence report".
**Bias.** Older and less active communities.
**Audience fit.** High.
**Links.** [Concordion](https://concordion.org), [FitNesse](https://fitnesse.org)

## Robot Framework

**What it is.** An open-source, keyword-driven automation framework. Tests are tables of keywords and arguments; higher-level keywords are composed from lower-level ones, so non-programmers can build vocabulary.
**Borrow.** Layered vocabulary: experts define low-level keywords, and policy writers compose them into domain-level ones. One answer to "who defines step meaning?".
**Bias.** Tabular syntax that reads less like prose than Gherkin.
**Audience fit.** Medium to high.
**Links.** [robotframework.org](https://robotframework.org)

## Controlled natural languages (Attempto Controlled English, SBVR Structured English)

**What it is.** Subsets of English with exact meaning. Attempto Controlled English (University of Zurich) translates unambiguously into first-order logic. SBVR (OMG's Semantics of Business Vocabulary and Business Rules) defines business vocabularies and rules, with a Structured English notation, e.g. "It is obligatory that each release has at least one approved test report".
**Borrow.** SBVR is the closest existing match to "controls and policies stated in plain language with precise meaning", including deontic "obligatory" and "permitted". Attempto shows how to make English parse to logic.
**Bias.** Writing correct controlled English takes training: it looks natural but is strict, and readers may assume more freedom than exists.
**Audience fit.** High to read, medium to write.
**Deep dive candidate.** Strong (SBVR especially).
**Links.** [Attempto](http://attempto.ifi.uzh.ch/site/), [SBVR (OMG)](https://www.omg.org/spec/SBVR/)

## Inform 7

**What it is.** A language for writing interactive fiction (Graham Nelson) whose source is English prose: "The kitchen is a room. A knife is in the kitchen." It is compiled to a working program and has been open source since 2022.
**Borrow.** The furthest anyone has pushed natural-language source, with documented lessons: very readable, but harder to write because of the gap between what looks valid and what parses. Also a strong example of rules and exceptions ("Instead of…").
**Bias.** A different domain entirely.
**Audience fit.** High to read; a cautionary tale for writing.
**Links.** [Inform 7](https://ganelson.github.io/inform-website/)
