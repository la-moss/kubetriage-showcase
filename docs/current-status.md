# KubeTriage — current status

**As of 14 December 2026.**

Public governed state only. Incident contents, candidate identities, and protected evaluation material are not published here.

## Diagnostic baseline

**Frozen diagnostic tag:** `v2.8.0-a6b-pre-s4-result-inventory-reviewed-baseline`  
**Commit:** `d3a1b85e5232a36192ed55aad9f84db090e88cc4`

The diagnostic engine has been frozen at this baseline since 5 August 2026. It has six read-only tools and seven failure classes, plus `insufficient_evidence`. Sixteen known limitations of v2.8 are written down.

A v2.9 engine fix (EGA-F-0001: one pod state seen through two tools was counted as two weak facts, found in the kind lab) is ready but held. It is logged as a known limitation of v2.8, recorded before any ground truth exists. Since December 2026, every engine change is prediction-first: the expected effect is written down before the code.

## Controlled evaluation

| Suite | Reviewed result |
| --- | ---: |
| Golden | 20/20 |
| Controlled holdout | 24/24 |
| Adversarial | 102/102 |
| Metamorphic | 67/67 |

Controlled holdout metrics:

| Metric | Result |
| --- | ---: |
| Top-1 accuracy | 100% |
| Brier score | 0.0557 |
| ECE | 0.2186 |
| False high confidence (≥ 0.80) | 0 |

These results describe behaviour on governed controlled corpora. **These corpora were built by the project itself.** They show that KubeTriage does what it was designed to do, not that it works on real incidents. On the holdout set, top-1 accuracy is 100% but the engine is under-confident (Brier 0.056, ECE 0.22).

The adversarial (A5A) corpus was re-frozen in December 2026 after fix 1 of the provenance-admission audit (see the README's "Recent work"), with digest `81a8f59d39126730134ea3268a98938be3ca567c46e09764f7511e858be45d49`, recorded in its freeze log and approved by the owner. All 102 cases keep their admission outcome. The metamorphic suite digest is unchanged (`b367b02266444c0b…`).

## Real-incident validation programme

Current governed state:

```text
acquisition window (protocol v1.2.0): CLOSED, 7 December 2026
next acquisition round: NOT OPEN (protocol v1.3.0 decided, being drafted)
V2 analysis methodology: FROZEN (sealed 22 August 2026)
V2 diagnostic execution: NOT STARTED
real ground truth: NONE WRITTEN
representability: UNADJUDICATED
evaluation cohort: ABSENT
scores/results/reveal: ABSENT
```

The programme was revived on 5 December 2026 after stalling at acquisition. Governed evaluation runs on a separate branch (`eval/v2.8`), so development continues on the main line.

The acquisition window under protocol v1.2.0 was formally closed on 7 December 2026. The closure is signed and dated, not backdated. A diversity assessment was recorded at the close. Not all diversity floors were met; some could not be established because the admission metadata does not record them. Shortfalls are recorded, not hidden.

Protocol v1.3.0 has been decided and is being drafted. It needs independent review, freezing and a 14-day cooling period before the next acquisition round.

During the close, an agent took an administrative step reserved for the owner. This process slip was reported and is logged in the decision record. A reviewed code change is planned so that a closure applies to its own protocol window only.

Whether v2.8 was run on real cases before V2 is not established; a sealed register of pre-V2 observations exists and stays sealed until V2 reveal.

The V2 blind real-incident analysis methodology has been independently reviewed and frozen before any V2 diagnostic result is produced.

Frozen methodology identity:

```text
bytes: 35136
SHA-256: 9a1f15dc0347d0bc7aecf0bf082e5029ea23e1426fd0405baf4e4a483ba5fb67
```

Freezing the methodology does not mean the evaluation has executed. No real incident has been run through V2, no real ground truth has been adjudicated, and no evaluation cohort, score, result, or reveal exists yet.

## Current programme

```text
frozen diagnostic baseline
        ↓
support-blind real-incident acquisition
        ↓
human admission
        ↓
ground-truth adjudication
        ↓
representability / coverage analysis
        ↓
frozen V2 methodology
        ↓
blind V2 real-incident execution
        ↓
evidence-driven revision, if justified
```

The current priority is to complete the real-incident validation path without changing the frozen diagnostic engine or evaluation method in response to eventual results.

## Next

- Protocol v1.3.0 package review and freeze.
- A reviewed baseline of the real-incident corpus tooling for round 3, then round 3.
- Ship v2.9 with a command-line interface and a replay-only container.
- One honest real-incident result.
- Write up the ML research (synthetic data only; see the README).

## Technical review

The implementation, tests, specifications, and technical review guide are in a private repository. See "For technical reviewers" in the README for how to ask for a review.

See the [showcase README](../README.md) for the current project overview.
