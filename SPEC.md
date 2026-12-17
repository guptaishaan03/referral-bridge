# ReferralBridge — SPEC

Produced with Matt Pocock's `to-spec` skill: synthesis of the design conversation, no interview. Glossary terms are defined in `GLOSSARY.md` and used consistently throughout.

## Problem Statement

When a primary-care doctor refers a patient to a specialist, that referral still travels as a fax, a scanned form, a portal upload, or a photo of an insurance card. The documents are messy: mixed handwriting, checkboxes, stamps, clinical notes in no fixed layout. Staff at the receiving practice retype everything by hand, verify insurance by phone and portal, guess at payer rules, and chase missing pages by phone tag. More than half of referrals in US healthcare are never completed. The patient, who is often sick and waiting on critical care, falls into a black hole between two offices, and nobody can even say where the referral currently stands.

The receiving practice's problem is not effort. It is that reading messy documents, knowing payer rules, and tracking handoffs are three different expert jobs being done manually, slowly, and invisibly.

## Solution

ReferralBridge is an AI referral-intake system that meets healthcare where it already works. It accepts referrals in the forms they already arrive in, reads them with a document model specialized for medical paperwork, extracts the essential information into structured fields with confidence scores, cross-checks the case against insurance eligibility and payer criteria before submission, and runs the whole journey through a guarded orchestration pipeline that validates before it writes, escalates to a human when it is unsure, and gives every party — referring provider, receiving provider, and patient — live visibility into where the referral stands.

The system's expertise is layered, the way the real work is layered:

1. **Reading expertise** — a vision-language extraction layer tuned on messy referral documents, not generic text.
2. **Insurance expertise** — a versioned payer-knowledge layer that knows eligibility rules and medical-necessity criteria, so denial risks are flagged before submission, not discovered weeks later.
3. **Process expertise** — an orchestration pipeline with guardrails: schema validation, confidence thresholds, human-in-the-loop review, full trace logging, and eval gates that block regressions.

## User Stories

1. As an intake staff member at a specialty practice, I want inbound faxes and uploads to be read automatically, so that I stop retyping referrals by hand.
2. As an intake staff member, I want every extracted field to carry a confidence score, so that I only review the fields the system is unsure about.
3. As an intake staff member, I want low-confidence or contradictory extractions routed to a review queue with the source document side by side, so that correcting them takes seconds, not a phone call.
4. As an intake staff member, I want missing documents identified per patient and per service (not generically), so that I know exactly what to chase and from whom.
5. As a billing staff member, I want insurance eligibility verified automatically at intake, so that coverage problems surface on day one instead of after the visit.
6. As a billing staff member, I want each referral checked against the payer's medical-necessity criteria before submission, so that preventable denials never get submitted.
7. As a billing staff member, I want a denial-risk flag to name the specific criterion that fails, so that I can fix the submission rather than guess.
8. As a practice manager, I want a live view of every referral's stage and age, so that I can see which patients are stuck and act today.
9. As a referring provider, I want to see the current status of every patient I referred, so that I never have to phone the specialist's office to ask whether a fax arrived.
10. As a patient, I want to know my referral was received, accepted, and scheduled, so that I am not left wondering whether I fell through the cracks.
11. As a patient, I want to be told promptly when something is missing from my referral, so that I can help unblock my own care.
12. As an intake staff member, I want prior-authorization packets assembled automatically from the extracted record and the payer's criteria, so that submission is a review step, not a writing task.
13. As a compliance officer, I want a complete, immutable trace of every automated decision on a referral, so that any outcome can be audited and defended.
14. As a compliance officer, I want no automated step to write into downstream systems without passing validation, so that bad extractions never silently become bad records.
15. As an ML engineer on the team, I want an eval harness with a golden set of referral documents, so that extraction quality is measured on every change and regressions block release.
16. As an ML engineer, I want extraction quality reported per field and per document type, so that I know exactly which paperwork the model still struggles with.
17. As an operations lead, I want the payer-knowledge layer versioned, so that when a payer changes its criteria I can see what changed, when, and which in-flight referrals it affects.
18. As a receiving provider, I want referrals routed to the right clinic, provider, and urgency lane automatically, so that urgent cases are never queued behind routine ones.
19. As an intake staff member, I want the system to work with the fax and document channels we already use, so that adoption needs no rip-out of our current tools and no retraining of referring offices.
20. As a practice manager, I want end-to-end timing measured per referral (arrival to scheduled), so that the system's value is a number I can see, not a promise.

## Implementation Decisions

- **One test seam.** The pipeline's public `process(referral_document) -> ReferralOutcome` interface is the single seam for end-to-end tests. Everything below it (extraction, verification, routing) is exercised through that seam, mirroring the seam discipline used in the skydive-harness project.
- **Ingestion module.** Accepts documents from fax-gateway, upload, and email channels behind one interface; normalizes every inbound item into a `ReferralDocument` (raw image/PDF + channel metadata + receipt timestamp). No channel-specific logic leaks past this module.
- **Extraction module.** A vision-language model specialized for medical documents produces a structured `ExtractedReferral` (patient, referring provider, requested service, diagnoses, insurance, urgency) with a per-field confidence score. The model is accessed behind an interface so the provider/fine-tune can be swapped; routing goes through the author's llm-gateway for cost control and telemetry.
- **Specialization strategy.** The extraction model is specialized by fine-tuning/adapters on referral-style documents (synthetic + de-identified corpora for this project), and its quality bar is set by the eval harness, not by demos. Extraction is schema-constrained: the model fills a fixed schema, it does not free-write.
- **Payer Knowledge module.** A versioned store of payer criteria sets (eligibility rules, medical-necessity criteria, required-document lists per service). Criteria are data, not prompts — every check is reproducible against a named criteria version.
- **Verification module.** Cross-checks an `ExtractedReferral` against (a) eligibility, (b) the payer's criteria set, and (c) required-document completeness. Output is a `VerificationReport`: pass/fail per check, the specific failing criterion, and a denial-risk level. Verification never mutates the referral.
- **Orchestration module.** A state machine drives each referral through stages: received → extracted → verified → (review if needed) → routed → authorization assembled → scheduled. Guardrails: schema validation before any downstream write; confidence thresholds gate automation; any failed check or low confidence moves the case to the human review queue with the reason attached; every transition is written to the trace log. No stage may be skipped, and irreversible actions (submitting an authorization) require either all checks green or explicit human approval.
- **Review Queue module.** The human-in-the-loop surface: side-by-side document and extraction, one-click field correction, approve/reject with reason. Corrections are captured as labeled data for the eval golden set.
- **Network module.** Read-only status views per audience (referring provider, receiving practice, patient), each showing only what that audience should see. Status is derived from the orchestration state machine — there is one source of truth, never a second status field to drift.
- **Trace & audit.** Every automated decision records: input document hash, model version, criteria version, extracted values, check results, and the actor (system or named human) for overrides. The trace is append-only.
- **Synthetic-first data.** Development and evaluation run on synthetic referral documents generated to mimic real messiness (handwriting fonts, stamps, skewed scans, missing pages). No real patient data is used in this project, ever.

## Testing Decisions

- Good tests exercise external behavior through the one pipeline seam: given a referral document (or a fixture set), assert the `ReferralOutcome` — extracted fields, verification report, final stage, and trace completeness.
- The eval harness holds a golden set of synthetic referral documents with known ground truth; per-field extraction accuracy and end-to-end completion rate are the headline metrics, gated in CI like the llm-gateway eval gate.
- Verification tests use fixture criteria sets: a referral that fails a named criterion must produce a report naming that criterion — behavior, not internals.
- Guardrail tests are first-class: a low-confidence extraction must land in the review queue; a failed check must block the authorization stage; a human override must appear in the trace.
- Prior art: the eval-gate pattern from llm-gateway and the loop-seam testing pattern from skydive-harness.

## Out of Scope

- Real patient data (PHI) and any real payer or EHR integration — this project proves the system on synthetic data.
- Training a vision model from scratch — specialization is fine-tuning/adapters on an existing vision-language model.
- Replacing the fax or forcing referring offices onto a new portal — the founding lesson of this design is the opposite.
- Voice agents for patient phone calls (a later phase; the orchestration seam leaves room for it).
- Scheduling optimization inside the receiving practice's calendar — ReferralBridge ends at a complete, verified, routed referral ready to schedule.

## Further Notes

- The design is modeled on the publicly described approach of Tennr (RaeLM, payer-criteria checking, referral network) — studied from public sources in December 2026 — and rebuilt as an original system with the author's own guardrail and eval discipline from llm-gateway and skydive-harness.
- Honest framing: the hard part of this domain is not the model demo, it is criteria correctness, guardrails, and auditability. The spec weights those accordingly.
- Build order (for the to-tickets step): ingestion + synthetic fixtures → extraction behind the seam → eval harness → verification against fixture criteria → orchestration with guardrails → review queue → network views.
