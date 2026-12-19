# 7. Regulated processes and what auditors expect

The rules real teams answer to today, studied for what a record must show to satisfy them, not as targets for Provenance. Fintech regimes (SOC 2, SOX) were removed from scope on 2026-12-19.

Status facts below were checked on 2026-12-19; regulations change, so recheck before relying on them.

---

## IEC 62304

**What it is.** The international standard for the medical device software lifecycle. Software is assigned a safety class (A, B, or C) by the harm it could cause, and the class sets how much process is required: development planning, requirements, architecture, unit and integration verification, release, maintenance, configuration management, and *problem resolution*.
**Borrow.** A ready-made list of what has to be traceable (requirement to design to test to release) and of evidence that scales with risk. The brief's medical-device scenarios come straight from it.
**Bias.** Describes activities and documents, not how to record them.
**Audience fit.** High. Regulatory and QA staff work with it daily.
**Links.** [IEC 62304 overview (Jama)](https://www.jamasoftware.com/requirements-management-guide/medical-devices/iec-62304/)

## FDA QMSR (ISO 13485)

**What it is.** The FDA's Quality Management System Regulation, which replaced the old Quality System Regulation and incorporates ISO 13485:2016 by reference. In effect since February 2, 2026. It covers design controls, document control, records, corrective and preventive action (CAPA), and management review.
**Borrow.** Design controls (design inputs, outputs, verification, validation, design reviews, design history) are exactly the chain Provenance wants to prove. CAPA is the formal version of "reconcile toward a good state".
**Audience fit.** High.
**Links.** [FDA QMSR](https://www.fda.gov/medical-devices/postmarket-requirements-devices/quality-system-qs-regulationmedical-device-good-manufacturing-practices)

## ISO 14971

**What it is.** The standard for medical device risk management: identify hazards, estimate and evaluate risks, put *risk controls* in place, verify that they work, and keep a risk management file throughout the product's life.
**Borrow.** Its chain of hazard, risk, risk control, and verification evidence has the same shape as control, attestation, and report. It also shows "controls" used in a sense close to Sasha's.
**Audience fit.** High.

## FDA 21 CFR Part 11

**What it is.** The FDA rule for when electronic records and signatures can replace paper. It requires audit trails (secure, computer-generated, time-stamped records of who did what), and electronic signatures that show the signer's printed name, the date and time, and the *meaning* of the signature (review, approval, responsibility), linked so they cannot be copied to another record.
**Borrow.** A concrete checklist for whether a Provenance signature would count to an FDA auditor. The "meaning of the signature" requirement maps neatly onto attestation types.
**Bias.** Assumes a controlled system with user accounts and validated software, close to the RBAC model Provenance avoids. A deep dive should check how a key-based signature satisfies the identity requirements.
**Audience fit.** High.
**Deep dive candidate.** Strong.
**Links.** [21 CFR Part 11 (eCFR)](https://www.ecfr.gov/current/title-21/chapter-I/subchapter-A/part-11)

## ALCOA+ data integrity

**What it is.** The regulators' shorthand for trustworthy records: Attributable, Legible, Contemporaneous, Original, Accurate, plus Complete, Consistent, Enduring, and Available. Used by FDA, MHRA, WHO, and others.
**Borrow.** A ready-made acceptance test for Provenance's record. Each letter can be checked against the design: signatures give attributable, timestamps give contemporaneous, append-only gives original and enduring.
**Audience fit.** High. QA staff know it by heart.

## HIPAA Security Rule checklist

**What it is.** The HIPAA Security Rule requires administrative, physical, and technical safeguards for electronic protected health information. Teams usually work from a checklist: risk analysis, workforce training, access control, *audit controls* (record and examine activity), *integrity* (protect data from improper change), authentication, and transmission security. Each item is "required" or "addressable". HHS proposed a major update in January 2025 (removing most "addressable" flexibility and adding items such as asset inventories); as of July 2026 the final rule is projected for July 2027.
**Borrow.** A checklist that teams already attest against, so a natural first set of example controls. Audit controls and integrity are directly what Provenance provides.
**Audience fit.** High.
**Links.** [Security Rule update delayed to 2027 (Holland & Knight)](https://hklaw.com/en/insights/publications/2026/07/hipaa-security-rule-amendments-now-projected-for-july-2027)

## GDPR right to be forgotten (Article 17)

**What it is.** People can ask an organization to erase their personal data, with exceptions such as legal obligations to keep records. Erasure has to reach every copy: production data, backups, logs, analytics, and processors.
**Borrow.** As Sasha framed it, the patient records being erased are not the Provenance record itself. The value is that erasure controls touch every system, which makes them a good stress test for controls that span a whole body of work and many teams' attestations ("this system has processed erasure request N"). Crypto-shredding is the usual technique if personal data ever does reach an immutable store.
**Audience fit.** High.
**Links.** [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/)

## NIST SSDF (SP 800-218) and the CISA secure software attestation form

**What it is.** The Secure Software Development Framework is NIST's set of practices for building software securely. CISA's "Common Form" asked software producers to attest that they follow key SSDF practices before US federal agencies could use their software. In January 2026, OMB memo M-26-05 rescinded that requirement; agencies now choose their own risk-based approach and may still ask for the form or an SBOM.
**Borrow.** A real, recent example of an organization-level self-attestation signed by an officer, and of how such requirements change. SSDF practices are a reusable control catalog.
**Audience fit.** High.
**Links.** [CISA attestation form](https://www.cisa.gov/secure-software-attestation-form), [M-26-05 summary (Covington)](https://www.insidegovernmentcontracts.com/2026/02/omb-rescinds-the-common-form-secure-software-attestation-requirement/)

## EU Cyber Resilience Act

**What it is.** EU regulation that sets cybersecurity requirements for products with digital elements sold in the EU. Vulnerability and incident reporting duties have applied since September 11, 2026; the rest applies from December 11, 2027. Makers need technical documentation, vulnerability handling, SBOMs, and conformity assessment. Medical devices covered by EU device regulations are largely excluded, but the documentation demands are typical of where regulation is heading.
**Borrow.** Another regime asking for evidence across the product lifecycle, which tests whether Provenance stays generic.
**Audience fit.** High.
**Links.** [CRA reporting is live (Travers Smith)](https://www.traverssmith.com/knowledge/knowledge-container/the-eu-cyber-resilience-acts-vulnerability-and-incident-reporting-requirements-are-now-live/)
