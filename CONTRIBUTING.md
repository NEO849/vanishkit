# Contributing to VanishKit

Thank you for considering a contribution. VanishKit is a privacy building block, so the bar for
changes that touch the redaction path is deliberately high: a regression here is a privacy leak, not
a cosmetic bug.

## Licensing of contributions (please read before your first PR)

VanishKit is **open-core with dual licensing**. The maintainer is the sole copyright holder and
offers the code both under AGPL-3.0 (to everyone) and under a separate commercial license (to
organisations that cannot use AGPL-3.0). That dual-license ability is what funds continued
maintenance — and it only survives if every line can be relicensed by the maintainer.

Therefore, contributions are accepted under the **Developer Certificate of Origin (DCO)** *plus* an
explicit relicensing grant:

> By submitting a contribution, you certify the DCO ([developercertificate.org](https://developercertificate.org))
> **and** you grant the maintainer the right to distribute your contribution under both the AGPL-3.0
> and the project's separate commercial license terms.

Sign your commits with `git commit -s` (adds a `Signed-off-by` line). A pull request whose commits
are not signed off cannot be merged. If a contribution grows large enough to warrant it, the
maintainer may ask for a signed Contributor License Agreement (CLA) in addition.

## What makes a good PR

- **Scope it tightly.** One change per PR. No drive-by refactors in the redaction core.
- **Prove the privacy invariant still holds.** Changes to detection, region modelling, the fill or
  the fail-closed guard must come with a test that fails if the guarantee breaks. Tests check the
  solution; they are not the solution.
- **No new runtime dependency on non-FLOSS model weights.** Non-commercial / research-only weights
  belong in the benchmark harness only, never in a shipped default. See [`docs/PROVENANCE.md`](docs/PROVENANCE.md).
- **Keep it on-device.** Nothing in the core may transmit media off the machine.
- **Match the house style.** Clear, honest wording. State what is proven versus measured versus
  assumed — never overclaim irreversibility beyond the solid interior.

## Reporting security issues

Do not open a public issue for a vulnerability — especially not one that could leak a real face.
See [`SECURITY.md`](SECURITY.md) for private disclosure.
