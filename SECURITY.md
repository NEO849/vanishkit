# Security Policy

VanishKit is a privacy tool, so its most serious failures are **privacy failures**: a mode that is
reversible when it claims not to be, an edge or motion case that leaks a recognizable face, or a
path that transmits media off the device.

## Threat posture (what the design assumes)

- **On-device only.** The core processes media locally and never transmits it. Any code path that
  would send content to a network is a security bug, not a feature.
- **Fail-closed.** If detection is missing, stale, or errors, the frame is redacted in the active
  mode rather than passed through. A change that makes the failure mode "leak" instead of "redact"
  is a critical regression.
- **Re-identification data is minimal.** The optional on-device gallery stores only 512-dimensional
  vectors, never a face image. Storing or exporting raw face imagery would be a security bug.
- **Non-generative.** The tool overwrites; it does not synthesize faces. It therefore does not fall
  under synthetic-media labelling obligations, and must not acquire a generative path without a
  corresponding review.

## Reporting a vulnerability

Please report privately. Open a
[GitHub security advisory](https://github.com/NEO849/vanishkit/security/advisories/new) for this
repository rather than a public issue — above all, **do not attach a real face** to any report; use
a synthetic or consented sample to demonstrate a leak.

We aim to acknowledge a report within a few days. Coordinated disclosure is appreciated: give us a
reasonable window to ship a fix before any public write-up.

## Scope

In scope: reversibility of a mode that claims irreversibility, edge/motion leaks, fail-open
regressions, any off-device transmission, and dependency/model-weight license or provenance issues
that break the FLOSS guarantee. Out of scope for now: the proprietary PriFrame application (report
those at [priframe.com](https://priframe.com)).
