<div align="center">

<img src="docs/hero.png" alt="VanishKit — on-device, destructive, measurably irreversible privacy redaction" width="900" />

<em>A small, framework-agnostic, free/libre library that removes faces and people from images,<br/>
video and the live camera with <b>no upload, no server, no account</b>. Its default is not a blur you can<br/>
undo — it is a destructive overwrite whose irreversibility is <b>measured and falsifiable</b>, not asserted.</em>

<br/>

![License](https://img.shields.io/badge/License-AGPL--3.0-1f7a33?style=flat-square&labelColor=0b0f14)
&nbsp;
![Runs](https://img.shields.io/badge/Runs-on--device_·_no_upload-1f7a33?style=flat-square&labelColor=0b0f14)
&nbsp;
![Target](https://img.shields.io/badge/Target-browser_·_WASM_·_WebGPU-2b3440?style=flat-square&labelColor=0b0f14)
&nbsp;
![Method](https://img.shields.io/badge/Method-non--generative_·_deterministic-2b3440?style=flat-square&labelColor=0b0f14)
&nbsp;
![Status](https://img.shields.io/badge/Status-pre--release_scaffold-8a5a2b?style=flat-square&labelColor=0b0f14)

<br/>

<a href="#why">Why</a> · <a href="#what">What it is</a> · <a href="#modes">Redaction modes</a> · <a href="#architecture">Architecture</a> · <a href="#research">The research</a> · <a href="#provenance">Model provenance</a> · <a href="#roadmap">Roadmap</a> · <a href="#license">License</a>

<sub>Sections below are collapsed — click a heading to expand.</sub>

</div>

> **Status — pre-release scaffold.** This repository is the public, AGPL-3.0 home of the VanishKit
> core. The reference implementation is being extracted from the on-device application
> [PriFrame](https://priframe.com); the first tagged FLOSS release is targeted at the start of the
> NGI Zero / NLnet grant period. The license, the architecture and the model-provenance posture
> below are fixed now so the project can be audited from day one. We would rather publish a narrow,
> honest core whose guarantees are measured than a broad one whose guarantees are hopes.

> **Intended use.** A privacy building block for people redacting their *own* media — journalists
> protecting sources, NGOs handling sensitive footage, anyone stripping identities before sharing.
> The library processes content locally and never transmits it.

---

<a id="why"></a>
<details>
<summary><img src="https://img.shields.io/badge/Why_this_exists-141820?style=for-the-badge&labelColor=0b0f14" alt="Why this exists" /></summary>

<br/>

The blur and pixelate redaction common in today's tools is **computationally reversible**. This is
not an opinion — it is measured in the literature:

- **Revelio** ([arXiv:2506.12344](https://arxiv.org/abs/2506.12344)) restores Gaussian-blurred faces
  to a **95.9%** re-identification rate and concludes blur "should not be used for face
  anonymization."
- **Fantômas** ([PoPETs 2024.4](https://arxiv.org/abs/2210.10651)) finds **11 of 15** tested
  anonymization methods at least partially reversible.

A wave of in-browser redaction tools appeared in 2026 — a real demand signal — but they ship
blur / pixelate / black-box with **no reconstruction-resistance claim**, and some explicitly disclaim
anonymization. VanishKit makes a different, narrower bet: when you redact to protect a real person,
the thing that matters is **whether the pixels can come back** — and whether you can *prove* they
cannot.

> **The honest one-liner.** The solid-fill interior is trivially irreversible — a constant region
> carries zero mutual information with the original, and solid redaction is decades old. That is
> *not* our contribution. The two open, currently unmeasured questions are where real systems still
> leak, and those are exactly what VanishKit exists to measure.

</details>

---

<a id="what"></a>
<details>
<summary><img src="https://img.shields.io/badge/What_it_is-141820?style=for-the-badge&labelColor=0b0f14" alt="What it is" /></summary>

<br/>

A reusable core, not an app. It is designed to be embedded — in browser extensions,
video-conferencing pipelines, CMS upload filters and research tooling — and is small enough to run
offline as part of the open web stack.

- **On-device by construction.** No upload, no server, no account. The media never leaves the
  machine.
- **Non-generative.** It does not synthesize a replacement face (no deepfake, no GAN). It
  *deterministically overwrites*. This keeps it outside the generative-AI attack surface and makes
  the result auditable.
- **Fail-closed.** If detection is missing, stale, or errors, the frame is redacted in the active
  mode rather than leaked. Safety is the default, not the happy path.
- **Model-light.** The destructive redaction core needs **no model at all** — only detection and
  optional re-identification depend on weights, and both have a license-clean FLOSS path (see
  [provenance](#provenance)). This is the strongest guarantee in the project: the privacy core is
  FLOSS independent of any model-licensing question.

</details>

---

<a id="modes"></a>
<details>
<summary><img src="https://img.shields.io/badge/Redaction_modes-141820?style=for-the-badge&labelColor=0b0f14" alt="Redaction modes — stated honestly" /></summary>

<br/>

VanishKit is honest about what each mode can and cannot promise. Only `solid` is the default, because
only `solid` carries a reconstruction-resistance guarantee for its interior.

| Mode | What it does | Interior irreversibility | Use when |
|---|---|---|---|
| **`solid`** (default) | replaces the region with a constant fill | **proven** — MI = 0 for the interior (a constant carries no information about the original) | you need the guarantee |
| `blur` | Gaussian blur over the region | **none** — deconvolution-reversible (Revelio: 95.9% re-ID) | preview / aesthetics only |
| `pixelate` | mosaic downsample | **none** — super-resolution-recoverable | preview / aesthetics only |

The research below is precisely about the places `solid` does **not** trivially hold: the mask
**edge** and **motion**.

</details>

---

<a id="architecture"></a>
<details>
<summary><img src="https://img.shields.io/badge/Architecture-141820?style=for-the-badge&labelColor=0b0f14" alt="Architecture" /></summary>

<br/>

The pipeline is a detector feeding a destructive fill, wrapped in a fail-closed guard. The redaction
path uses **no recognizer** — which is what makes the research benchmark (a recognizer-based attack)
non-circular by construction.

```mermaid
flowchart TD
    I[frame in] --> D{detector present<br/>and fresh?}
    D -->|"&nbsp;&nbsp;no / stale / error&nbsp;&nbsp;"| FC[fail-closed:<br/>redact whole frame]
    D -->|"&nbsp;&nbsp;yes&nbsp;&nbsp;"| R[region model<br/>grow-only, motion-hardened]
    R --> H[hard-alpha edge<br/>no feathered leak band]
    H --> F[destructive fill<br/>solid · blur · pixelate]
    F --> O[frame out]
    FC --> O

    O -. "&nbsp;&nbsp;optional, on-device&nbsp;&nbsp;" .-> G[(re-ID gallery<br/>512-d vectors only<br/>never a face image)]

    classDef safe fill:#13231a,stroke:#2ea043,color:#d7ddd6;
    classDef core fill:#161c24,stroke:#4f6f5b,color:#cbd3cb;
    classDef warn fill:#2a2113,stroke:#d8a44a,color:#e9e0cf;
    class FC,H safe;
    class R,F core;
    class D warn;
```

Full data flow, the fail-safe invariant and the trust boundary: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

</details>

---

<a id="research"></a>
<details>
<summary><img src="https://img.shields.io/badge/The_research_·_measured_not_asserted-141820?style=for-the-badge&labelColor=0b0f14" alt="The research — what gets measured" /></summary>

<br/>

The central deliverable is not the fill — it is a public, falsifiable way for anyone to verify (or
refute) the guarantees. Two artifacts that do not exist today:

1. **Reconstruction-resistance benchmark.** A versioned, reproducible attacker suite —
   deconvolution (Wiener / Richardson–Lucy / diffusion deblur) against `blur`, super-resolution
   (Real-ESRGAN / face restoration) against `pixelate` — scored by re-identification from an
   **independent** recognizer chosen for attacker realism (architecturally distinct from any shipped
   embedder), at a fixed false-match rate. It measures the **edge-leak band** and the recovered
   region — not the trivial solid interior. Benchmarks run on **consented or synthetic faces only**,
   never scraped real faces.
2. **Per-frame leak-rate-under-motion curves.** The fraction of frames that expose any sharp face
   pixel versus head velocity, with and without grow-only prediction — turning today's unmeasured
   in-code motion constants into measured data.

</details>

---

<a id="provenance"></a>
<details>
<summary><img src="https://img.shields.io/badge/Model_provenance_·_FLOSS_verified-141820?style=for-the-badge&labelColor=0b0f14" alt="Model provenance — FLOSS, verified" /></summary>

<br/>

A weight's code license is not its *model* license. VanishKit ships only models whose **weights** are
FLOSS, behind a pluggable detector/embedder interface. Full per-weight audit:
[`docs/PROVENANCE.md`](docs/PROVENANCE.md).

| Role | Default (Apache-2.0) | Zero-doubt fallback |
|---|---|---|
| Detector + landmarks | MediaPipe FaceLandmarker | YuNet (MIT) |
| Re-ID embedder | AuraFace glintr100 | SFace (Apache-2.0) |

Non-commercial / research-only weights (e.g. AdaFace, InsightFace `buffalo_*`, GFPGAN/CodeFormer) are
**excluded** from the shipped defaults. Research-only recognizers appear in the benchmark harness as a
*measurement oracle only* — never as a shipped runtime dependency.

</details>

---

<a id="roadmap"></a>
<details>
<summary><img src="https://img.shields.io/badge/Roadmap-141820?style=for-the-badge&labelColor=0b0f14" alt="Roadmap" /></summary>

<br/>

| | Milestone | Output |
|---|---|---|
| M1 | Dependency & model provenance/license audit | published audit + provenance-clean default set |
| M2 | Formal redaction safety invariant | machine-checkable spec + threat model (reusable test oracle) |
| M3 | Reconstruction-resistance benchmark | versioned, reproducible attacker suite + results |
| M4 | Per-frame leak-rate-under-motion curves | measured data replacing in-code constants |
| M5 | Accuracy × latency × size Pareto | CI-reproducible measurement across WASM / WebGPU |

</details>

---

<a id="license"></a>
<details>
<summary><img src="https://img.shields.io/badge/License-141820?style=for-the-badge&labelColor=0b0f14" alt="License" /></summary>

<br/>

VanishKit is licensed under the **GNU Affero General Public License v3.0** — see [`LICENSE`](LICENSE).

The project is **open-core with dual licensing**. As sole copyright holder, the maintainer can grant
a separate commercial license ("sell exceptions") to organisations that cannot use AGPL-3.0 — the
mechanism that funds continued maintenance without closing the commons. Contributions are accepted
under a Developer Certificate of Origin with an explicit relicensing grant so this remains possible;
see [`CONTRIBUTING.md`](CONTRIBUTING.md). Security posture: [`SECURITY.md`](SECURITY.md).

</details>

---

<div align="center">

**Built by [NEO849](https://github.com/NEO849).** Extracted from the on-device application [PriFrame](https://priframe.com) — the proprietary validation vehicle, not the beneficiary.

![License](https://img.shields.io/badge/License-AGPL--3.0-1f7a33?style=flat-square&labelColor=0b0f14)
&nbsp;
![On-device](https://img.shields.io/badge/On--device_·_no_upload-1f7a33?style=flat-square&labelColor=0b0f14)

Copyright © 2026 Michael Fleps (NEO849). AGPL-3.0 — see [`LICENSE`](LICENSE).

</div>
