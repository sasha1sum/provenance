# 3. Envelopes and signatures

How signed content is wrapped, verified, timestamped, countersigned, and encrypted, and what makes a signature meaningful to an auditor.

---

## Cryptography basics

**What it is.** The study note Sasha asked for: digital signatures (a private key signs; anyone with the public key verifies), hashes, and encryption.
**Key points for Provenance.**
- A public key is meant to be public. "Leaking" it reveals nothing secret: it lets others verify signatures and, in some schemes, encrypt to the key holder. The real risks are a leaked *private* key, or not knowing which public key is genuine.
- A signature proves that whoever held a private key signed exact bytes. It does not prove who that person is; tying keys to people is the PKI problem Provenance leaves out.
- Hashes give tamper evidence. Signatures give attribution. Timestamps give ordering.
**Audience fit.** High if written as a primer; worth a deep dive as Sasha's study topic.

## Envelope encryption (KMS pattern, JWE, HPKE RFC 9180)

**What it is.** Data is encrypted with a random *data key*, and the data key is then encrypted (wrapped) for each recipient's public key. Cloud key services use this pattern; JWE is the JSON format for it; HPKE (RFC 9180) is a modern standard for encrypting to a public key.
**Borrow.** The brief's idea that the root key serves envelope encryption. The pattern lets content be shared with several readers, or "forgotten" by destroying the data key (crypto-shredding).
**Watch.** Encryption gives confidentiality, not attribution. Proving that a contributor "touched" data needs a signature, so this note should pin down what the brief's idea needs from each.
**Audience fit.** Low.
**Links.** [RFC 9180](https://www.rfc-editor.org/rfc/rfc9180)

## DSSE

**What it is.** "Dead Simple Signing Envelope", used by in-toto. It signs the payload bytes together with a payload type, and nothing else, so there is no need to canonicalize JSON.
**Borrow.** Minimal by design. It shows how to avoid a whole class of signature bugs by signing exact bytes plus their type.
**Bias.** Supports multiple signatures, but has no notion of countersigning or time.
**Audience fit.** Low.
**Links.** [DSSE spec](https://github.com/secure-systems-lab/dsse/blob/master/envelope.md)

## JOSE / JWS (RFC 7515) and COSE (RFC 9052)

**What it is.** The two general-purpose signing envelope standards. JWS (part of JOSE) is JSON-based and underlies JWTs. COSE is the CBOR-based (binary) counterpart and is what SCITT signed statements use.
**Borrow.** Standard, well-supported envelopes that an independent verifier can check with off-the-shelf libraries. Headers carry metadata such as key ID, content type, and time.
**Bias.** Large option spaces with a history of implementation mistakes (algorithm confusion).
**Audience fit.** Low.
**Links.** [RFC 7515](https://www.rfc-editor.org/rfc/rfc7515), [RFC 9052](https://www.rfc-editor.org/rfc/rfc9052)

## OpenPGP and CMS detached signatures

**What it is.** Two long-standing ways to sign a file without changing it: a separate signature file. OpenPGP (RFC 9580) is common for software releases and email; CMS (PKCS #7, RFC 5652) underlies S/MIME, code signing, and signed PDFs.
**Borrow.** Decades of use and many independent verifiers, a strong fit for "audit with a different tool". Detached signatures leave the original record untouched.
**Bias.** OpenPGP brings the web of trust and key servers; CMS usually brings X.509 certificates (PKI).
**Audience fit.** Low to medium. Signed PDFs are familiar to regulatory staff.
**Links.** [RFC 9580](https://www.rfc-editor.org/rfc/rfc9580), [RFC 5652](https://www.rfc-editor.org/rfc/rfc5652)

## Sigstore keyless signing and Cosign

**What it is.** Signers log in with an identity provider, get a certificate valid for minutes, sign, and the event is recorded in Rekor. No long-lived keys to manage.
**Borrow.** Shows one answer to key management that Provenance could stay neutral toward: a Sigstore signature could be one kind of signature Provenance accepts.
**Bias.** Identity-centric and reliant on public services. The opposite of "keys are provided".
**Audience fit.** Low.
**Links.** [Cosign docs](https://docs.sigstore.dev/cosign/signing/overview/)

## Notary Project (Notation)

**What it is.** A CNCF project for signing and verifying artifacts in OCI registries. Verification is driven by a *trust policy* file: which signing identities are trusted for which artifacts.
**Borrow.** Separates "this signature is valid" from "this signer counts here", which mirrors Provenance's line between tamper evidence (trust) and policy.
**Bias.** X.509 based, registry-centric.
**Audience fit.** Low.
**Links.** [notaryproject.dev](https://notaryproject.dev)

## Countersignatures and multi-signature

**What it is.** A countersignature is a signature over another signature or signed document ("I reviewed and approve what Alice signed"). Multi-signature means several independent signatures on the same content; threshold schemes need k of n.
**Borrow.** Sign-offs, reviews, and director overrides are naturally countersignatures over someone else's attestation. Worth checking how COSE, CMS, and PDF signing represent them.
**Bias.** Threshold cryptography adds key ceremony, which Provenance may not need: separate signatures plus a policy saying "two reviewers" may be enough.
**Audience fit.** High as a concept ("countersign" is everyday language).

## Trusted timestamps (RFC 3161)

**What it is.** A Time-Stamp Authority signs a hash plus the current time, proving the data existed then. Used to keep signatures valid after the signing certificate expires.
**Borrow.** Ordering and "when" independent of the signer's own clock. Matters for "contemporaneous" records in regulated work. Transparency-log receipts are an alternative.
**Bias.** Requires trusting a timestamp authority.
**Audience fit.** Medium.
**Links.** [RFC 3161](https://www.rfc-editor.org/rfc/rfc3161)

## Canonical encoding (JCS RFC 8785, deterministic CBOR)

**What it is.** Rules so that the same data always serializes to the same bytes, for example key order, number format, and whitespace. JCS covers JSON; CBOR (RFC 8949) defines deterministic encoding.
**Borrow.** If a signed record is ever re-serialized, by a different tool for instance, canonical encoding is what keeps the signature verifiable. The alternative (DSSE's approach) is to always sign and keep the original bytes.
**Bias.** None strong. It is a design choice to make knowingly.
**Audience fit.** Low.
**Links.** [RFC 8785](https://www.rfc-editor.org/rfc/rfc8785)

## Signature chains with key rotation (TUF)

**What it is.** The Update Framework secures software update systems. A *root* role signs which keys hold which roles, delegates to others, supports thresholds, and rotates keys by having the old root sign the new one. Expiry dates are built into every role.
**Borrow.** Very close to the brief's root: a first key, with an expiry, that signs all other trust and can hand off. TUF's handling of compromise and rotation addresses the brief's open questions on hand-offs and leaked keys.
**Bias.** Roles are about permission ("who may sign targets"), which Provenance explicitly avoids. Borrow the mechanics, not the permission model.
**Audience fit.** Low.
**Links.** [TUF specification](https://theupdateframework.github.io/specification/latest/)
