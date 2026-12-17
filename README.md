# ReferralBridge

**AI referral intake that meets healthcare where it already works.**

When a doctor refers a patient to a specialist, the referral still travels by fax and scanned paperwork. Staff retype it by hand, check insurance by phone, and guess at payer rules — and more than half of referrals are never completed. The patient disappears into a black hole between two offices.

ReferralBridge is a spec-stage system that attacks that black hole the way the problem actually breaks:

1. **Reading expertise** — a vision-language extraction layer specialized for messy medical documents (handwriting, checkboxes, skewed scans), producing structured fields with per-field confidence scores.
2. **Insurance expertise** — a versioned payer-knowledge layer: eligibility verification and medical-necessity criteria checks that flag denial risks *before* submission, naming the exact failing criterion.
3. **Process expertise** — a guarded orchestration pipeline: validation before any write, confidence thresholds, a human review queue for anything uncertain, an append-only audit trace, and an eval harness with a golden set that gates quality in CI.
4. **Visibility** — live referral status for the referring provider, the receiving practice, and the patient, all derived from one state machine.

The founding lesson, learned from studying Tennr's public approach: **do not try to kill the fax.** Every failed attempt tried to change how healthcare behaves. The winning move is to plug into the paperwork exactly as it exists and read it better than anyone.

## Status

Spec complete (see [SPEC.md](SPEC.md), written with Matt Pocock's `to-spec` skill). Domain language in [GLOSSARY.md](GLOSSARY.md). Next step: break the spec into module-sized tickets with `to-tickets`, then build behind one test seam — the pipeline's `process(referral_document) -> ReferralOutcome` interface.

Development runs on **synthetic referral documents only**. No real patient data, ever.

## Design lineage

- Guardrail and eval-gate discipline from [llm-gateway](https://github.com/guptaishaan03/llm-gateway)
- One-seam testing and ticket discipline from [skydive-harness](https://github.com/guptaishaan03/skydive-harness)
- Domain approach studied from Tennr's public materials (RaeLM, payer-criteria checking, referral network), December 2026
