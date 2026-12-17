# GLOSSARY — ReferralBridge

Domain terms, used consistently in the spec, tickets, and code.

- **Referral** — a request from one provider (the referring provider) for a patient to receive a service from another provider (the receiving provider). The unit of work in this system.
- **ReferralDocument** — the raw artifact a referral arrives as: fax image, scanned form, portal upload, or photo, plus channel metadata and receipt time.
- **ExtractedReferral** — the structured record produced by reading a ReferralDocument: patient, referring provider, requested service, diagnoses, insurance, urgency — each field with a confidence score.
- **Intake** — the receiving practice's front-office process of accepting, completing, and routing a referral.
- **Eligibility** — whether the patient's insurance plan covers them for the requested service at the receiving provider, verified against payer data.
- **Payer Criteria** — a payer's published rules for a service: medical-necessity conditions, required documentation, and authorization requirements. Stored as a versioned **Criteria Set**.
- **Criteria Set** — one payer's criteria for one service at one version. Every verification names the exact Criteria Set it ran against.
- **Verification** — the cross-check of an ExtractedReferral against eligibility, the Criteria Set, and document completeness. Produces a **VerificationReport**.
- **VerificationReport** — pass/fail per check, the specific failing criterion where applicable, and an overall denial-risk level. Verification never mutates the referral.
- **Denial Risk** — the assessed likelihood that the payer would deny the authorization or claim as submitted, with the reason attached.
- **Prior Authorization** — the payer approval that must be obtained before certain services are delivered.
- **Orchestration** — the state machine that moves a referral through its stages and enforces guardrails at each transition.
- **Guardrail** — a non-bypassable check at a stage boundary: schema validation, confidence threshold, verification pass, or human approval for irreversible actions.
- **Review Queue** — the human-in-the-loop surface where low-confidence or failed-check cases wait for a person, with the reason attached.
- **Trace** — the append-only audit record of every automated decision and human override on a referral.
- **Network View** — a read-only, audience-specific status view (referring provider, receiving practice, patient) derived from orchestration state.
- **Golden Set** — the fixed set of synthetic referral documents with known ground truth used by the eval harness to gate quality.
