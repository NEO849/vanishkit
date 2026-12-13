# Architecture

VanishKit is a detector feeding a destructive fill, wrapped in a fail-closed guard. This document
states the data flow, the fail-safe invariant, and the trust boundary. It is the design contract the
reference implementation (extracted from PriFrame) must satisfy.

## Data flow

```mermaid
flowchart TD
    I[frame in] --> D{detector present<br/>and fresh?}
    D -->|no / stale / error| FC[fail-closed:<br/>redact whole frame in active mode]
    D -->|yes| R[region model<br/>grow-only, asymmetric EMA,<br/>motion-hardened]
    R --> H[hard-alpha edge<br/>no feathered leak band for destructive modes]
    H --> F[destructive fill]
    F --> S1[solid: constant fill — MI = 0 interior]
    F --> S2[blur: reversible, preview only]
    F --> S3[pixelate: reversible, preview only]
    S1 --> O[frame out]
    S2 --> O
    S3 --> O
    FC --> O
    O -.optional, on-device.-> G[(re-ID gallery:<br/>512-d vectors only,<br/>never a face image)]

    classDef safe fill:#13231a,stroke:#2ea043,color:#d7ddd6;
    classDef core fill:#161c24,stroke:#4f6f5b,color:#cbd3cb;
    classDef warn fill:#2a2113,stroke:#d8a44a,color:#e9e0cf;
    class FC,H,S1 safe;
    class R,F core;
    class D,S2,S3 warn;
```

## The fail-safe invariant

The core property, which milestone M2 turns into a machine-checkable specification:

> **At no point may a frame leave the pipeline less redacted than the active mode requires.**

Three concrete rules follow from it:

1. **Fail-closed on detection loss.** If the detector returns nothing, returns a stale result, or
   errors, the pipeline redacts the whole frame in the active mode. The absence of a detection is
   treated as "redact everything," never as "pass through."
2. **Grow-only region model.** The redaction region may grow to cover a moving or newly uncertain
   face but may not shrink faster than an asymmetric smoothing bound allows. A face that briefly
   leaves and re-enters detection stays covered across the gap.
3. **Hard-alpha edge for destructive modes.** A feathered (anti-aliased) mask edge blends
   `α·effect + (1 − α)·sharp original`, leaking a band of real pixels along the boundary. Destructive
   modes force a hard alpha edge so the boundary carries no recoverable original signal.

## Why only `solid` is guaranteed

For a constant-fill interior, the output pixels are independent of the input pixels: the mutual
information between the redacted interior and the original is zero. There is nothing to invert.
`blur` and `pixelate` are information-preserving transforms and are therefore recoverable (see
[`../README.md`](../README.md) for the deblur / super-resolution literature); they are offered for
preview and aesthetics, never as a privacy guarantee.

The two places where even `solid` is **not** trivially irreversible — the mask **edge band** and
**motion** — are exactly what the benchmarks (M3) and the leak-rate-under-motion harness (M4)
measure.

## Trust boundary

- **Everything is on-device.** There is no server, no upload, no account. The media never crosses
  the machine boundary; the only persistent state is the optional re-ID gallery, which holds
  512-dimensional vectors and never a face image.
- **The core needs no model.** Detection and optional re-identification depend on model weights; the
  destructive fill and the fail-safe guard do not. This is deliberate: the privacy-critical code is
  FLOSS and auditable independent of any model-licensing question.

## Targets

The core is framework-agnostic and designed to run in the browser over WASM and WebGPU backends, so
it can be embedded in extensions, video-conferencing pipelines, CMS upload filters and research
tooling without a server component. The accuracy × latency × size trade-off across backends is
measured in M5.
