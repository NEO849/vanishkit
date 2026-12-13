# Model provenance and license audit

"Fully FLOSS" for a model-using library means the **weights** are FLOSS, not merely the inference
code. A permissively licensed loader shipping non-commercial weights is not FLOSS. This document is
the living record of that audit (milestone M1). Every verdict is traced to a primary source.

> **Scope of the claim.** FLOSS here refers to the license of the *shipped artifact*. AGPL-3.0 is
> compatible with permissive weights (MIT / Apache-2.0 / BSD) and incompatible with GPL-2.0-only and
> with non-commercial / research-only weights. A model's undeclared *training data* is a separate,
> documented residual risk, not a license defect.

## Shipped defaults (Apache-2.0)

| Role | Model | Code | Weights | Verdict | Note |
|---|---|---|---|---|---|
| Detector + 478-pt landmarks | MediaPipe FaceLandmarker | Apache-2.0 | Apache-2.0 (bundled model-card PDFs) | FLOSS | archive the model-card PDFs as the license record; bundle coverage not yet confirmed in writing by the vendor |
| Re-ID embedder | AuraFace glintr100 | — | Apache-2.0 | FLOSS | publisher states commercial use is permitted; training data undeclared (residual risk, carried in the security audit) |

## Zero-doubt fallback (MIT + Apache-2.0)

A fully MIT/Apache path with no provenance gap, behind the same pluggable interface, for anyone with
zero tolerance for an undeclared-training-data residual:

| Role | Model | Code | Weights | Verdict |
|---|---|---|---|---|
| Detector | YuNet (OpenCV Zoo) | MIT | MIT | FLOSS, cleanest |
| Re-ID embedder | SFace (OpenCV Zoo) | Apache-2.0 | Apache-2.0 | FLOSS, cleanest |

The fallback trades a little quality (SFace is 128-d and measured weaker at cross-identity
separation; YuNet provides a 5-point box, not the dense 478-point mesh) for zero provenance doubt.

## Excluded from shipped defaults

Not FLOSS at the weight level; **never** a shipped runtime dependency:

| Model | Why excluded |
|---|---|
| AdaFace | code MIT, but pretrained **weights are non-commercial** (Michigan State University license) |
| InsightFace `buffalo_*` / SCRFD / RetinaFace weights | non-commercial research license |
| GFPGAN / CodeFormer | non-commercial / research terms |

## Research harness is not a dependency

The reconstruction-resistance benchmark (M3) measures redaction against the strongest available
attacker. A real-world attacker respects no license, so the benchmark may use a research-only
recognizer (e.g. InsightFace ArcFace r100) as a **measurement oracle**. This is a test-time tool,
run off the device, and is **never** imported by the shipped library. It does not affect the FLOSS
status of the distributed artifact.

## Residual risks (carried, not hidden)

- **AuraFace training data is undeclared** — no open-data / reproducibility claim is possible; the
  Apache-2.0 grant protects the downstream user contractually but does not cure the audit question.
  Tracked for the end-of-project security review.
- **MediaPipe bundle license** is derived from the bundled model-card PDFs, not a central written
  vendor confirmation; the YuNet/MIT path is the mitigation.
