# VolMax Studio Lab — Independent Technical Verification

**You build the system. We independently verify whether the evidence supports trusting it.**

Independent audits of AI models, software, technical data and engineering systems.
*Frozen rules. Reproducible evidence. Bounded conclusions.*

## What we verify

| Area | Typical questions |
|---|---|
| **AI & ML Verification** | Does the evaluation hold up? Is there train/test leakage? Does the result reproduce? |
| **Software & Data Integrity** | Does the code produce correct numbers? Can a defect be reproduced with a test? |
| **Battery & Energy Systems** | Do SOH/RUL models, BESS telemetry and acceptance evidence support the performance claim? |
| **Technical Evidence & Documentation** | Is each claim traceable to evidence? Is the evidence sufficient for the conclusion? |

**Who it is for:** engineering teams, AI and software companies, energy developers, investors, lenders' advisors and insurers who need an independent check before relying on a result.

## What you receive

A written, reproducible report with: a defined verification scope · evidence-based findings · reproducible test cases where applicable · severity assessment · an independent verdict within the agreed scope · prioritized recommendations · explicit limitations.

Possible outcomes: **Supported** · **Contradicted** · **Not demonstrated** (the evidence is insufficient for a definitive conclusion; this does not mean the claim is false). Our conclusions are not predetermined by the desired outcome: we do not promise a favorable result or a defect. Remediation, if wanted, is a separate engagement and is never presented as independent verification of our own fix.

No certification, accreditation or regulatory approval is implied.

## Engage

Independent technical audits · Fixed-scope reviews · B2B contract engagements

- **Direct B2B inquiry:** volmax.core@gmail.com — VolMax Studio Lab d.o.o., based in Serbia; engagements conducted remotely worldwide, subject to contractual and legal feasibility
- **Website:** [www.volmax-studio.rs](https://www.volmax-studio.rs)
<!-- UPWORK: add "- **Hire via Upwork:** <final profile URL>" here once the owner supplies it. -->

## Public evidence

Independent demonstrations and research on open data and open-source software — not client engagements.

**Does the software produce correct results?** Reproducible defects in software we did not write, reported upstream with tests. For open pull requests, the finding is as reported in the PR under its stated reproduction conditions and has not yet been confirmed by the maintainers (status as of December 2026):

| Project | Finding | Status |
|---|---|---|
| [PowSyBl #4241](https://github.com/powsybl/powsybl-core/pull/4241) | MatpowerImporter silently dropped pure resistive shunts | Merged upstream |
| [PyProBE #418](https://github.com/ImperialCollegeLondon/PyProBE/pull/418) | Ambiguous unit-column matching could make capacity hash-seed-dependent | Merged upstream |
| [FlexMeasures #2876](https://github.com/FlexMeasures/flexmeasures/pull/2876) | Resolution-dependent unit conversion after resampling | Submitted, open |
| [battery-data-toolkit #150](https://github.com/ROVI-org/battery-data-toolkit/pull/150) | Checker mutated raw data in place; HDF5 export failed | Submitted, open |
| [canopen #687](https://github.com/canopen-python/canopen/pull/687) | Silent overflow in 24/40/48/56-bit integer packing | Submitted, open |
| [ocpp #796](https://github.com/mobilityhouse/ocpp/pull/796) | OCPP 2.1 SoC/SoH serialized under wrong wire keys | Submitted, open |
| [lightcone-cli #298](https://github.com/LightconeResearch/lightcone-cli/pull/298) | Inherited BASH_ENV variable ran host shell init before every recipe | Submitted, open |

Our own software: [`Power_Signal_Tools_Portfolio`](https://github.com/VolMax-Studio/Power_Signal_Tools_Portfolio) — a test-covered signal-processing library used as the measurement layer of our audits (author-generated, not an independent audit).

**Does the ML evaluation hold up?**
- [`oscgrid-measurement-audit`](https://github.com/VolMax-Studio/oscgrid-measurement-audit) — independent reproduction of a public dataset's train/test split (source-recording grouping, class concentration, channel coverage); reported upstream ([issue #15](https://github.com/AIRI-Institute/oscgrid/issues/15), [PR #16](https://github.com/AIRI-Institute/oscgrid/pull/16), open).
- [`Battery_Health_Portfolio`](https://github.com/VolMax-Studio/Battery_Health_Portfolio) — author-generated SOH/RUL research, led by its limits.

**Does the energy system meet its claims?**
- ERCOT: [`volmax-ercot-anole-audit`](https://github.com/VolMax-Studio/volmax-ercot-anole-audit) and [`volmax-ercot-batcave-audit`](https://github.com/VolMax-Studio/volmax-ercot-batcave-audit) — the same public telemetry source and the same frozen rules produced opposite outcomes: Anole demonstrated its 240 MW / 480 MWh nameplate under the preregistered tests; Bat Cave did not demonstrate 100 MW from public telemetry (peak observed output 72.61 MW; dispatch instructions never exceeded 84.5 MW, so this is not evidence that the asset cannot reach 100 MW). Bat Cave archive: [DOI 10.5281/zenodo.21416615 (v1.0.4)](https://doi.org/10.5281/zenodo.21416615).
- [`volmax-aemo-dispatch-audit`](https://github.com/VolMax-Studio/volmax-aemo-dispatch-audit) — 16 NEM units.
- [`bess-field-evidence`](https://github.com/VolMax-Studio/bess-field-evidence) — PNNL/EPRI ENW: five descriptive energy ratios from 74.5% to 88.9%; contractual RTE remains Not Demonstrated.
- [`volmax-battery-verification-lab`](https://github.com/VolMax-Studio/volmax-battery-verification-lab) — public v0.1 demonstrator ([live](https://volmax-battery-verification-lab.vercel.app)). Not an EU Digital Battery Passport, UL 1974 certification or FAT/SAT result.
- Full record, including adverse and limited verdicts: [audit registry](AUDIT_REGISTRY.md).

**Does the evidence justify the conclusion?**
- [`bess-priority-evidence-showcase`](https://github.com/VolMax-Studio/bess-priority-evidence-showcase) — synthetic, illustrative casebook: when operational records prove a priority contract was respected, prove a breach, or support neither.

## Method

`claim pinned verbatim → falsifiable sub-claims → rules frozen before evaluation → licence/provenance check → execution → verification → limitations → bounded verdict → archived package`

Verdicts come from a fixed vocabulary: **Demonstrated · Verified · Verified with Limitations · Inconsistent · Not Demonstrated · Not Verified · Deferred · Unfalsifiable-as-Stated**

The method has developed over time; not every historical project used public preregistration, DOI archival or the identical protocol. Each repository states what was done.

A formal proof establishes derivability inside a formal system, not that the formal statement captures the intended real-world claim. Hashes and signatures establish artifact identity, not semantic correctness.

Our own errors remain visible in the public record. If you reproduce different numbers from ours, open an issue — we will re-run the analysis and publish the correction.

## Research

- [`P10-Verification-Method`](https://github.com/VolMax-Studio/P10-Verification-Method) and [`p10-core`](https://github.com/VolMax-Studio/p10-core) — the verification method and its Lean-oriented core.
- [`p10-underdetermination-profile`](https://github.com/VolMax-Studio/p10-underdetermination-profile) — release candidate for a third-party-verifiable `NotDemonstrated(reason=underdetermined)` binding with two witness worlds.
- [`representation-lifting-s1`](https://github.com/VolMax-Studio/representation-lifting-s1) — preregistered Lean 4 experiment; blind evaluation pending, no outcome claimed.
- [`primitive-composition-square-content-s1`](https://github.com/VolMax-Studio/primitive-composition-square-content-s1), [`rotation-gap-fano-lean-certificates`](https://github.com/VolMax-Studio/rotation-gap-fano-lean-certificates) — formal mathematics and scientific reproduction.
- [`Open-Market-Notes`](https://github.com/VolMax-Studio/Open-Market-Notes) — reproducible descriptive baselines of public electricity-market telemetry.

---

**Ivan Nestorov** · VolMax Studio Lab d.o.o. · Serbia · Decades of hands-on industrial electrical experience
[ORCID 0009-0006-7940-9539](https://orcid.org/0009-0006-7940-9539) · volmax.core@gmail.com · [www.volmax-studio.rs](https://www.volmax-studio.rs)
