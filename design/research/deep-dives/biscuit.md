# Deep dive: Biscuit tokens

Survey phase, deep dive 1 of the [suggested list](../README.md#suggested-deep-dives). Written 2026-12-19 from the current [Biscuit specification](https://github.com/eclipse-biscuit/biscuit/blob/main/SPECIFICATIONS.md) on the `main` branch, which covers Datalog up to v3.3.

**Nothing here is a decision.** It records how Biscuit works, where its ideas line up with the Provenance brief, and where they pull against it. Biscuit's own vocabulary (block, check, rule, policy, authorizer) is kept when describing Biscuit. In Biscuit, "rule" is the Datalog term for "derive this fact when these facts hold". It is not a proposal for Provenance's vocabulary, which avoids that word.

## Contents

1. [Biscuit in one paragraph](#1-biscuit-in-one-paragraph)
2. [Signature mechanics](#2-signature-mechanics)
3. [Datalog scoping: whose facts count](#3-datalog-scoping-whose-facts-count)
4. [Mapping onto Provenance](#4-mapping-onto-provenance)
5. [Gaps against the brief](#5-gaps-against-the-brief)
6. [Ideas worth carrying forward](#6-ideas-worth-carrying-forward)
7. [Open questions for a design session](#7-open-questions-for-a-design-session)
8. [Sources](#8-sources)

## 1. Biscuit in one paragraph

A Biscuit is a bearer token: an ordered list of **blocks**. Block 0, the **authority block**, is signed by a **root key** and states what the token grants. Anyone who holds the token can append another block, which may only narrow what the token allows. They cannot remove or change earlier blocks without breaking the signatures. Each block holds Datalog **facts**, **rules** and **checks**. A service that receives the token (the **authorizer**) adds its own facts about the request, runs Datalog over everything, requires every check to pass, and then walks its **allow/deny policies** in order to decide. A **third-party block** is a block that some other party also signs with its own long-lived key, so its contents can be trusted as coming from that party.

## 2. Signature mechanics

### 2.1 A key per block, chained forward

Every block carries three things: its serialized Datalog, the **public key for the next block**, and a **signature made with the key the previous block named**.

```
Block 0 (authority): data_0, next_key pk_1, signed by root sk_0
Block 1:             data_1, next_key pk_2, signed by sk_1
Block 2:             data_2, next_key pk_3, signed by sk_2
Proof:               sk_3 (the private key for pk_3)
```

- The root private key signs only block 0. After that, each new key pair is generated at random for the next step and is **ephemeral**: the spec says it is "meant to be destroyed as soon as" it is used.
- The token carries the **private** key for the last block's `next_key` in a field called the **proof**. That is what lets any holder append: they sign a new block with that key, generate a fresh pair, and replace the proof with the new private key.
- Since signature format v1, each block's signed payload also includes **the previous block's signature** (`PREVSIG`). This ties each block to the exact chain before it, not just to the previous key. Labels such as `\0BLOCK\0` and `\0NEXTKEY\0` separate the fields, so one kind of payload can never be mistaken for another.
- Algorithms: Ed25519 (default) and ECDSA on P-256 or P-384. The algorithm can differ from block to block.

**What the chain proves.** The blocks are in this order, none were removed or changed, and the first was issued by the root key holder. **What it does not prove**: who appended blocks 1 onward. An ephemeral key identifies nobody, and anyone holding the token can append.

### 2.2 Sealing

A holder can **seal** a token instead of passing on the next private key. They sign the last block (and its signature) with that private key, put the signature in the proof as `finalSignature`, and discard the key. Nobody can append after that. The verifier checks the chain as usual, then checks the final signature against the last `next_key`.

### 2.3 Third-party blocks (external signatures)

A third-party block carries a second signature from a long-lived **external key**, alongside the normal chain signature.

- **What the external party signs:** a v1 "external" payload made of the block's Datalog **plus the previous block's signature**. Because of that, the signed block can only be used in that one token, at that one position. The authority block can never carry an external signature.
- **The chain signature covers the external signature too**, so it cannot be removed or swapped later.
- **The request/response exchange.** The third party never needs to see the token:
  1. The holder makes a `ThirdPartyBlockRequest`. In v1 this is essentially just the previous block's signature.
  2. The holder sends it, with whatever domain information is needed, to the third party.
  3. The third party writes a Datalog block, signs it, and returns `ThirdPartyBlockContents` (the block plus the external signature).
  4. The holder appends it like any other block.
- **Isolation.** A third-party block starts with a fresh symbol table and an empty public key table. It cannot borrow names or keys from the token, because the signer never saw the token. This isolation came out of a 2024 security fix. In older formats a forged request could get a third party to sign Datalog that trusted the wrong key (CVE-2024-41949 and related advisories).

### 2.4 Revocation identifiers

- A block's **revocation ID is its signature bytes**. A token of *n* blocks has *n* IDs.
- Revoking means the authorizer keeps a list of revoked IDs and rejects any token that contains one. Revoking block *k* kills every token derived from that point.
- Revocation lives **outside** the token. The token cannot revoke itself.
- Caveat: ECDSA signatures are malleable (two valid forms per signature), so the spec lists both forms for ECDSA blocks. Ed25519 has one form. Any design that uses signatures as identifiers inherits this concern.

### 2.5 What the verifier needs

- **The root public key**, or a set of root keys and the token's optional `rootKeyId` hint to pick one. Nothing else is needed to check the chain. Block keys and external keys travel inside the token.
- **To give third-party blocks meaning**, the verifier, or the token's own Datalog, must name the external public keys it is willing to trust (see section 3). A valid external signature by itself makes nothing trusted.
- Its own facts (time, request details, revocation list), checks, and allow/deny policies.
- **Safety limits**: a step limit on Datalog evaluation, and optional limits on token size, number of blocks, whether third-party blocks are allowed, and so on.

## 3. Datalog scoping: whose facts count

This is the part of Biscuit closest to "every claim has a source".

### 3.1 Facts remember where they came from

- Every fact carries an **origin**: the set of block IDs that made it exist. A fact written in block 3 has origin `{3}`. The authorizer has its own ID.
- A fact **derived** by a rule has, as its origin, the union of the rule's block and the origins of every fact it matched. So derived conclusions carry their full lineage.
- Each rule, check and policy has a set of **trusted origins**. It only matches facts whose whole origin set falls inside that set.

### 3.2 Defaults lean toward restriction

- By default a block's rules and checks trust **the authority block, the block itself, and the authorizer**.
- By default the authorizer trusts **only the authority block and itself**.
- So a fact added in a later block, such as `right("file2", "read")`, is invisible to the authorizer. This stops a holder from granting themselves more rights. Later blocks can add checks that must pass, but by default they cannot add facts that count.

### 3.3 `trusting` annotations widen the scope

A block, or a single rule, check or policy, can declare extra trusted origins:

- `trusting authority`: the default.
- `trusting previous`: every earlier block. Only allowed inside blocks.
- `trusting ed25519/<public key>`: any block carrying an external signature by that key.

Annotations add up. The current block and the authorizer are always trusted. For example, an authorizer that accepts a group membership only when an identity provider signed it:

```
allow if user($u), group($u, "admins") trusting ed25519/<idp key>;
```

The important property: **trust is attached to a key, and checked per statement**. Different checks can trust different keys. A fact signed by key A never satisfies a check that only trusts key B.

### 3.4 The rest of the language, briefly

- Values: integers, strings, byte arrays, dates, booleans, null, sets, arrays and maps (arrays, maps and null since v3.3).
- Expressions in rule bodies: comparisons, string prefix/suffix/regex, set operations, and closures such as `.any()` and `.all()`.
- **No negation inside rules.** The limited forms are `check all` (every match must satisfy the expression) and `reject if` (fail if anything matches, since v3.3).
- Checks: `check if`, `check all`, `reject if`. Every check in every block must pass. Policies (`allow if`, `deny if`) live only in the authorizer and are tried in order.

## 4. Mapping onto Provenance

These are *possible* readings, set side by side to see what fits. None is proposed.

| Provenance idea (from the brief) | Nearest Biscuit mechanism | How well it fits |
| --- | --- | --- |
| Root: the first signing key, signs for the topic, states how long the provenance is valid | Root key signs the authority block. The authority block could hold topic facts and an expiry check | Close. But in Biscuit, the root's signature does not extend to later signers. |
| "Trust" = public keys used to verify signatures, about tampering, not permission | External public keys in `trusting` annotations | Close. Biscuit also treats a key as "whose facts I'll accept", not as a role. |
| Attestation = "I attach my name to what I say", containing claims | Third-party block: Datalog facts plus an external signature | Close for the signing. The facts are machine Datalog, not readable sentences. |
| Every claim and control has a source | Fact origins; derived facts carry the union of their sources | Very close, and more precise than the brief asks for: conclusions keep their lineage too. |
| Controls/policies say what must be true, and can require evidence | Checks (in any block) and allow/deny policies (authorizer only) | Partial. Checks fit "must be true". Policies are a permission decision, not a report of which controls are met. |
| Teams attest "this scan report meets this control" | A third-party block from the team's key with a fact like `meets(control, report_digest)`, and a control-side check that trusts that team's key | Mechanically clean (example below). |
| Attestations narrow which controls apply ("AWS microservice in the EU") | Facts that make control checks conditional, e.g. `applies($c) <- region("eu"), ...` | Workable. Biscuit has no notion of a control "not applying" beyond writing it into the logic. |
| Tools attest ("this is a documentation change") with a key we own | Third-party block from a tool's key | Same as for teams. A tool is just another key. |
| Record holds evidence (reports), not subjects | Facts can carry digests and, since v3.3, maps | Possible, but tokens are meant to be small (cookie-sized). Large evidence would sit outside, referenced by digest. |
| Not a PKI: keys are given, not explained | Biscuit never asks where keys came from; the authorizer just supplies them | Close. |

### 4.1 Worked example (illustrative only)

A deployment record where a security team attests that a scan report meets control SC-7, and the control trusts only that team's key. Biscuit's own syntax, to show the mechanics. It is not a candidate syntax for Provenance.

```
// Block 0, signed by the root key (the topic)
deployment("ABC", "1.0.0", "us-east-1");
check if time($t), $t <= 2027-12-31T00:00:00Z;   // validity window

// Block 1, third-party block signed by the pipeline's key
built_from("ABC", "1.0.0", "main", "sha256:9f2c...");

// Block 2, third-party block signed by the security team's key
scan_report("sha256:41ab...", "ABC", "1.0.0");
meets("SC-7", "sha256:41ab...");

// Verifier side: the control
check if meets("SC-7", $r), scan_report($r, "ABC", "1.0.0")
  trusting ed25519/<security team key>;
```

What this shows:

- The check passes only if the `meets` fact came from a block the security team signed. The same fact written by anyone else, or by the pipeline, is ignored.
- The verifier can query which block, and so which key, supplied each fact. That is "who DID what".
- The pipeline's facts are invisible to the SC-7 check unless it also trusts the pipeline key. Trust is explicit, statement by statement.

What it also shows: **every meaningful block has to be a third-party block.** Ordinary appended blocks are signed only by ephemeral keys, so they say nothing about who added them. Provenance would use the external signature as the main signature and the chain mostly as tamper evidence.

### 4.2 Where controls would live

Biscuit offers two places:

- **In the verifier (authorizer).** Controls are supplied at check time, separately from the record. This fits "verification can be audited externally by a different tool". But then the control's own source is not in the record.
- **In a block.** Checks in any block must pass for the token to be valid. A policy author could add a signed block holding controls, so the controls themselves have a source. Caveat: a block's checks see only what that block trusts, so the author must name which keys they trust.

The brief says both claims and the things that state what must be true always have a source. The second placement matches that better. Biscuit allows it, but the default patterns in its docs put the deciding policy in the authorizer.

### 4.3 Time, expiry and sign-offs that go stale

Sasha's point (2026-12-19): releases build toward a rough date, and if one slips by a month, sign-offs made along the way time out. Many things in a provenance need to be short-lived. How Biscuit handles time:

- **The verifier supplies the time.** There is no clock in the token. The authorizer adds a fact like `time(2027-03-01T09:00:00Z)`, and checks compare against it. Blocks carry no timestamp of their own, so a token cannot say *when* a block was added unless someone writes that in as a fact.
- **Expiry is just a check.** The usual pattern puts `check if time($t), $t <= <date>` in the authority block. Since every check in every block must pass, the whole token stops working after that date.
- **Per-sign-off expiry, two ways:**
  - *As a check in the sign-off's own block.* The team's block includes its own time check. Simple, but if it expires, **the whole token fails**, not just that sign-off.
  - *As a fact the control reads.* The team's block states `meets("SC-7", $report)` and `valid_until("SC-7", <date>)`. The control checks both, trusting the team's key, and compares the date with `time`. A stale sign-off then fails only the controls that depend on it. That is closer to "this approval timed out, get it again".
- **Extending expiry by appending: not in Biscuit as designed.** Appended blocks can only add checks. They can't remove or loosen the authority block's expiry check, so the only way to extend is to issue a new token.
- **But the fact-based pattern would allow extension.** If expiry is written as "some trusted `valid_until` date is still in the future", a later block signed by a trusted key can add a later date, and the check passes again. Adding facts only ever makes such checks easier to pass, which fits append-only. The cost: the same property means an earlier, longer date can't be shortened without `reject if` or something like revocation.

## 5. Gaps against the brief

Sasha clarified on 2026-12-19 that a provenance is **event-sized, not long-term**. It lives for weeks or months, not years. Think of a topic as a topic of conversation: when the same subject comes up again in a new context, that is a new provenance, not more entries in the old one. So the gaps are ordered with that in mind. Lifespan matters much less than first thought, and linking between provenances matters much more.

1. **No links between tokens.** This is the biggest gap. If every new context gets its own provenance, a release, its artifacts, its test results and an earlier conversation on the same subject all live in separate records that need to point at each other. Biscuit has nothing for this. Each token stands alone with exactly one root, and nothing in the format refers to another token. The brief's idea of the root key "relating" several topics has no counterpart either. A token could hold another token's digest or revocation ID as an ordinary fact, but Biscuit gives that no meaning, and the verifier would have to fetch and check the other token itself. Signature binding (section 2.3) shows how one block ties itself to what came before. A link to another provenance would need the same idea across records.
2. **Linear, not a DAG.** Blocks form a single chain. A third-party block is bound to the previous signature, so two teams attesting at the same time cannot both append to the same point: one has to re-sign against the other's block. The brief wants bundles that "stitch together and grow together". Within one event-sized provenance, parallel attestation is still likely (a scan and a review landing the same afternoon), so this still matters, though a short-lived record may have fewer of these collisions.
3. **Leans toward permission.** The whole design is attenuation: later blocks may only restrict, and facts from later blocks are untrusted by default. The final output is allow or deny. Provenance is about who did what, and later additions are *meant* to add weight. You can turn the defaults around with `trusting`, but you are working against the grain.
4. **Appending is anonymous unless externally signed.** The bearer model means anyone with a copy of the token holds the next private key and can append. For a shared, growing record, that means anyone can add unattributed blocks. They can be ignored, but they cannot be stopped.
5. **Not human-readable.** Tokens are Protocol Buffers, with strings replaced by symbol-table numbers. The Datalog text form is for printing and debugging. Neither is close to "never feels like coding" for policy writers and testers.
6. **Lifespan: a smaller gap than it first looked.** Biscuit tokens are meant to live minutes or hours, be carried in a request, and be thrown away. There is no history and no notion of versions. A provenance that lasts weeks or months is still longer-lived and is read by people afterwards, possibly an auditor. But the difference is one of degree, not of kind. Biscuit already has an expiry pattern (a time check in the authority block), and it matches the brief's root "stating how long the whole provenance is valid".
7. **Revocation is out of band.** Revocation needs a list held by the verifier. In an append-only record, withdrawing or superseding an attestation would more naturally be a new entry that says so.
8. **Size assumptions.** Designed to fit in an HTTP cookie. Evidence like scan reports would have to be held elsewhere and referenced by digest. An event-sized record is smaller than a years-long one, so this may matter less.
9. **Monotonic logic, with exceptions.** Without negation, adding facts can never make a passing check fail. That suits an append-only record. `reject if` and deny policies break this on purpose. Which controls should be allowed to fail as evidence piles up ("no critical findings") is a real design question, and Biscuit's answer is one data point.

## 6. Ideas worth carrying forward

These are worth a closer look, whatever form Provenance takes.

- **Origin sets on every fact, including derived ones.** This answers "where did this conclusion come from" mechanically, all the way down.
- **Trust named per statement, by key.** A control says which keys it accepts evidence from. This fits "trust is about tampering, not permission" and avoids building RBAC.
- **Sign without seeing the whole record.** The third-party exchange lets a team or tool attest to a specific point in a record knowing only a small handle (the previous signature). That is a model for hand-offs between organizations.
- **Bind each signature to what came before.** Including the previous signature in the signed payload prevents an attestation from being lifted into another record. A DAG version would bind to several parents instead of one, and the same idea could bind one provenance to another it refers to.
- **Labels inside signed payloads.** Field separators such as `\0EXTERNAL\0` and `\0PREVSIG\0` stop one kind of signature being passed off as another. A lesson learned the hard way (the 2024 advisories).
- **Sealing as "closing" a record.** A final signature that prevents further appends could correspond to closing a release, without needing a server.
- **Verifier safety limits.** Step limits and size limits matter if anyone can append content that a verifier then evaluates.

## 7. Open questions for a design session

- If every attestation carries a long-lived signature anyway, does Provenance need Biscuit's per-block ephemeral chain at all, or just "each entry signs its parents"?
- Should controls carry their own trust list (as a block's `trusting` does), should the verifier supply it, or both?
- What does a DAG version of "bind to the previous signature" look like when two teams add evidence in parallel?
- When a topic comes up again in a new context, how does the new provenance point at the earlier one? By digest, by topic name, by the root key, or something else? And what should a verifier check about the provenance it points to?
- Is origin tracking for derived conclusions something auditors would want to see, or only engine-level detail?
- Which controls are allowed to become false as more evidence arrives (the `reject if` question)?
- Expiry per sign-off: should a stale sign-off fail only the controls that rely on it (the fact-based pattern in 4.3), or the whole provenance?
- Can a provenance's own expiry be extended by an appended entry, and whose key may do that? The root's only, or anyone the relevant control trusts? If it can be extended, can it also be shortened?
- Who says *when* something was signed? Biscuit has no timestamps on blocks. Does Provenance need trusted time for sign-offs, or is the signer's own stated date enough?
- When an auditor checks a closed provenance later, which "now" is used: the time of the audit, or the time the release went out?
- Withdrawing an attestation: a revocation list outside the record, or a new signed entry inside it?
- Does the root sign only the start of the record (as in Biscuit), or does it also need to vouch for later trusts (as the brief currently says: "it signs all other trusts")?

## 8. Sources

- [Biscuit specification (SPECIFICATIONS.md, main branch)](https://github.com/eclipse-biscuit/biscuit/blob/main/SPECIFICATIONS.md): sections on Scopes, Datalog fact generation, Revocation identifiers, Cryptography, Appending a third-party block. Read 2026-12-19.
- [Biscuit protobuf schema](https://github.com/eclipse-biscuit/biscuit/blob/main/schema.proto)
- [Biscuit website and docs](https://www.biscuitsec.org)
- [biscuit-auth Rust crate, third-party example](https://docs.rs/crate/biscuit-auth/6.0.0/source/examples/third_party.rs)
- [HSEC-2024-0009: public key confusion in third-party blocks (CVE-2024-41949)](https://haskell.github.io/security-advisories/advisory/HSEC-2024-0009.html)
- [GHSA-5hcj-rwm6-xmw4 (CVE-2024-41948, Java implementation)](https://osv.dev/vulnerability/GHSA-5hcj-rwm6-xmw4)
