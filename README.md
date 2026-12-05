# VolMax Studio Lab — Independent Technical Research & Verification

We check whether the evidence behind a technical result supports relying on it: energy and battery systems, engineering software, technical data and ML evaluations.

*Defined scope, documented evidence and conclusions limited to what was tested.*

## Services

| Area | Typical questions |
|---|---|
| **Energy & battery systems** | Do BESS telemetry, acceptance data or SOH/RUL models support the performance claim? |
| **Energy & engineering software** | Does the model or library produce correct numbers? Can a defect be reproduced with a test? |
| **Technical data & measurements** | Is a measurement meaningful, or only numerically correct? Is the data fit for the conclusion? |
| **Technical evidence & documentation** | Is each claim traceable to its supporting records? Are the records sufficient for the conclusion? |
| **AI & ML evaluation** | Does the evaluation hold up? Is there train/test leakage? Does the result reproduce? |

**For:** engineering teams, energy developers and operators, software vendors, investors, lenders' technical advisors and insurers who need an independent check before relying on a result.

**You receive:** a written report with defined scope, evidence-based findings, reproducible test cases where applicable, severity assessment, conclusions, prioritized recommendations and explicit limitations.

**Possible outcomes:** Supported · Contradicted · Not demonstrated (insufficient evidence; not a finding that the claim is false).

We do not promise a favourable result or a defect. Remediation, if wanted, is a separate engagement and is never presented as independent verification of our own fix. No certification, accreditation or regulatory approval is implied.

## Engage

Fixed-scope reviews · independent technical audits · B2B contract engagements

- **Inquiries:** volmax.core@gmail.com
- **Company:** VolMax Studio Lab d.o.o., Serbia. Engagements are remote and worldwide, subject to contractual and legal feasibility.
- **Website:** [www.volmax-studio.rs](https://www.volmax-studio.rs)

## Featured technical studies

- [**Grid Witness**](https://github.com/VolMax-Studio/volmax-grid-witness-showcase) — real BESS measurements from EPFL, AEMO and RWTH Aachen; exploratory field-data analysis.
- [**Energy Model Assurance**](https://github.com/VolMax-Studio/volmax-energy-model-assurance) — simulation metric validity and physical applicability.
- [**libmodbus Assurance**](https://github.com/VolMax-Studio/volmax-libmodbus-assurance-showcase) — bounded formal verification and runtime testing of industrial communication software.

## How to read our public work

The studies below are research and demonstrations using open data and open-source software, not client engagements. Our own software is identified separately.

| Label | Meaning |
|---|---|
| **Independent verification** | The object under test is third-party work; conclusions are assessed against stated criteria. This does not imply an external review of our study. |
| **Internal adversarial review** | A separate reviewer (including AI-assisted review where applicable) within VolMax challenged the study. The scope of review varies; this is not external or peer review. |
| **Exploratory** | Results worth reading, but the study was not fully reviewed or its protocol was set after some data had been seen. |
| **Author-generated** | Our own software or research, not an audit of a third party. |

Public showcases report results, figures and limitations. Some analysis code and execution evidence are retained privately. Public examples and consistency checks do not constitute full independent reproduction unless explicitly stated.

## Selected technical studies

### Energy-system modelling & optimisation software
- [**Energy Model Assurance**](https://github.com/VolMax-Studio/volmax-energy-model-assurance) (`v1.0.0`):
  - One unchanged PySAM battery fixture produced a reported capacity factor of +∞, 31.79 %, 0 % or −31.79 %, depending only on normalization inputs.
  - The bounded normalization hypothesis is supported; this does not establish an upstream defect.
- [**FlexMeasures Resolution Integrity**](https://github.com/VolMax-Studio/volmax-flexmeasures-resolution-showcase) (`v1.0.0`):
  - A constant 4 kW over 2 h was reported as 2, 4 or 32 kWh when the sensor and report resolutions differ.
  - Internal adversarial review: Verified with Limitations.
  - Reported upstream in [issue #2868](https://github.com/FlexMeasures/flexmeasures/issues/2868) and [PR #2876](https://github.com/FlexMeasures/flexmeasures/pull/2876); both are open and not confirmed by maintainers.
- [**PyPSA Store Weightings**](https://github.com/VolMax-Studio/volmax-pypsa-store-weightings-showcase) (`v1.0.0`):
  - In a fixed, idle, non-cyclic Store with standing loss, v1.4.0 returned 9.70299 vs 9.63013 MWh for two four-hour partitions (reference: 9.60596 MWh).
  - The maintainers already describe this first-step convention. Exploratory; historical verification of v1.4.0.

- [**Seven Energy Software Systems**](https://github.com/VolMax-Studio/volmax-energy-software-assurance-showcase) (`v1.0.0`):
  - Seven exploratory offline studies covering oemof.solph, Calliope, ETHOS.TSAM, Battery Data Format, cellpy, gridstatus and pySunSpec2. None established the tested failure hypothesis within scope; returned market-data impact was not established for gridstatus. Internal adversarial review; no external or peer review.

### Battery & BESS evidence
- [**Grid Witness — Response Is Not Compliance**](https://github.com/VolMax-Studio/volmax-grid-witness-showcase) (`v1.0.0`):
  - Real EPFL, AEMO and RWTH M5BAT battery data show clear physical response but cannot establish compliance on their own.
  - Exploratory.
- [**Battery Early Observability**](https://github.com/VolMax-Studio/volmax-battery-early-observability-showcase) (`v1.0.0`):
  - A stricter re-analysis of outcome-selected replicate pairs yielded one correct sustained time-local signal in 6 pairs, at 99.6% of the faster cell’s observed crossing-time upper bound; the strictest pool yielded 0/5. Different selected pools, not population success rates or prospective validation.
  - Exploratory, post-exposure.
- [**Bipolar Pulse Evidence Assurance**](https://github.com/VolMax-Studio/bipolar-pulse-evidence-assurance) (`v1.0.1`):
  - Scalar-ambiguity and representation audit of a public bipolar-pulse battery diagnostic dataset.
  - One exact scalar collision in a fixed DEV slice; not a general claim about battery diagnostics. Internal review: Pass with Limitations; development partition only.
- **Field evidence:**
  - ERCOT [`volmax-ercot-anole-audit`](https://github.com/VolMax-Studio/volmax-ercot-anole-audit) and [`volmax-ercot-batcave-audit`](https://github.com/VolMax-Studio/volmax-ercot-batcave-audit) applied the same rules to the same public source, with opposite outcomes.
    - Anole demonstrated 240 MW / 480 MWh under the preregistered tests.
    - Bat Cave did not demonstrate 100 MW from public telemetry. Its peak observed output was 72.61 MW, but dispatch never exceeded 84.5 MW, so this is not evidence that the asset cannot reach 100 MW. Archive: [DOI 10.5281/zenodo.21416615](https://doi.org/10.5281/zenodo.21416615).
  - [`volmax-aemo-dispatch-audit`](https://github.com/VolMax-Studio/volmax-aemo-dispatch-audit) covers 16 NEM units.
  - [`bess-field-evidence`](https://github.com/VolMax-Studio/bess-field-evidence) (PNNL/EPRI ENW) gives descriptive energy ratios of 74.5–88.9 %; contractual RTE is not demonstrated.
- **Demonstrators:**
  - [`volmax-battery-verification-lab`](https://github.com/VolMax-Studio/volmax-battery-verification-lab) ([live](https://volmax-battery-verification-lab.vercel.app)). Not a Digital Battery Passport, UL 1974 or FAT/SAT result.
  - [`bess-priority-evidence-showcase`](https://github.com/VolMax-Studio/bess-priority-evidence-showcase): a synthetic casebook.

### Power-system measurements & data
- [**COMTRADE Evidence — When Is a Harmonic Measurement Meaningful?**](https://github.com/VolMax-Studio/volmax-comtrade-evidence-showcase) (`v1.0.0`):
  - RMS/Parseval checks pass on all 30 channels. A steady-state THD-F value is reported on only 12; the rest abstain as non-stationary.
  - Synthetic and real records are kept separate. Exploratory.
- [`Power_Signal_Tools_Portfolio`](https://github.com/VolMax-Studio/Power_Signal_Tools_Portfolio) is a test-covered signal-processing library used as our measurement layer. Author-generated.

### Industrial communication & control software
- [**libmodbus v3.2.0 Assurance**](https://github.com/VolMax-Studio/volmax-libmodbus-assurance-showcase) (`v1.0.0`):
  - Bounded model checking and runtime checks found no memory-safety or undefined-behaviour defect within the verified scope.
  - One caller-precondition boundary was characterized.
  - Internal adversarial review: Verified with Limitations.
- [**OpenEMS OCPP Sample Admission**](https://github.com/VolMax-Studio/volmax-openems-ocpp-sample-admission-showcase) (`v1.0.0`):
  - In the tested OpenEMS revision and EVCS configurations without a configured `Power.Active.Import` measurand, a late OCPP meter sample left the immediate power unchanged but replaced the reference for the next derived-power calculation. No documented sample-admission contract violation established.
  - Internal adversarial review: Verified with Limitations (bounded).
  - The question was raised in a [comment on OpenEMS PR #4151](https://github.com/OpenEMS/openems/pull/4151#issuecomment-7411508584); no maintainer answer reported as of 5 December 2026.

### AI & ML evaluation
- [`oscgrid-measurement-audit`](https://github.com/VolMax-Studio/oscgrid-measurement-audit):
  - Independent reproduction of a public oscillogram dataset's train/test split, examining source-recording grouping and class concentration.
  - Reported upstream in [issue #15](https://github.com/AIRI-Institute/oscgrid/issues/15) and [PR #16](https://github.com/AIRI-Institute/oscgrid/pull/16); both open.
- [`genomic-model-assurance`](https://github.com/VolMax-Studio/genomic-model-assurance) (release 0.1.0):
  - Verification workflow and a reproducible FP16 overflow in a public genomic model, reported in [GENA_LM #35](https://github.com/AIRI-Institute/GENA_LM/issues/35) (open).
  - Further results are withheld pending licence clarification.
- [`Battery_Health_Portfolio`](https://github.com/VolMax-Studio/Battery_Health_Portfolio) is SOH/RUL research, led by its limits. Author-generated.

## Upstream contributions

Fixes and reports to software we did not write. Status snapshot from the profile review on 5 December 2026. Open submissions describe reported findings within their stated reproduction conditions; maintainer confirmation is not implied.

| Project | Finding | Status |
|---|---|---|
| [PowSyBl #4241](https://github.com/powsybl/powsybl-core/pull/4241) | MatpowerImporter silently dropped pure resistive shunts | **Merged** |
| [PyProBE #418](https://github.com/ImperialCollegeLondon/PyProBE/pull/418) | Ambiguous unit-column matching could make capacity hash-seed-dependent | **Merged** |
| [FlexMeasures #2876](https://github.com/FlexMeasures/flexmeasures/pull/2876) | Resolution-dependent unit conversion after resampling | Open |
| [battery-data-toolkit #150](https://github.com/ROVI-org/battery-data-toolkit/pull/150) | Checker mutated raw data in place; HDF5 export failed | Open |
| [canopen #687](https://github.com/canopen-python/canopen/pull/687) | Silent overflow in 24/40/48/56-bit integer packing | Open |
| [ocpp #796](https://github.com/mobilityhouse/ocpp/pull/796) | OCPP 2.1 SoC/SoH serialized under wrong wire keys | Open |
| [lightcone-cli #298](https://github.com/LightconeResearch/lightcone-cli/pull/298) | Inherited BASH_ENV ran host shell init before every recipe | Open |
| [oscgrid #16](https://github.com/AIRI-Institute/oscgrid/pull/16) | Optional source-recording-grouped validation split | Open |
| [OpenEMS PR #4151 (comment)](https://github.com/OpenEMS/openems/pull/4151#issuecomment-7411508584) | Question on late meter-sample handling | Documented observation, unanswered |

Additional historical records and December publications, including limited and not-demonstrated outcomes: [audit registry](AUDIT_REGISTRY.md).

## Principles

- Preregistered studies fix claims and evaluation rules before evaluation. Exploratory and post-exposure work is identified explicitly.
- Verdicts use a fixed vocabulary, and "not demonstrated" is reported as readily as a positive result.
- Every study states its scope, its version pins and what it cannot show.
- A formal proof shows derivability inside a formal system. Hashes show artifact identity. Neither proves real-world correctness on its own.
- Reproducible discrepancies are welcome via repository issues. We will investigate them and publish corrections where warranted.
- Methods have developed over time. Not every historical project used the same protocol, and each repository states what was done.

## Research

- [`P10-Verification-Method`](https://github.com/VolMax-Studio/P10-Verification-Method) and [`p10-core`](https://github.com/VolMax-Studio/p10-core): the verification method and its Lean-oriented core.
- [`p10-underdetermination-profile`](https://github.com/VolMax-Studio/p10-underdetermination-profile): a release candidate for a third-party-verifiable `NotDemonstrated(reason=underdetermined)` binding.
- [`representation-lifting-s1`](https://github.com/VolMax-Studio/representation-lifting-s1): a preregistered Lean 4 experiment. Blind evaluation is pending, and no outcome is claimed.
- [`primitive-composition-square-content-s1`](https://github.com/VolMax-Studio/primitive-composition-square-content-s1) and [`rotation-gap-fano-lean-certificates`](https://github.com/VolMax-Studio/rotation-gap-fano-lean-certificates): formal mathematics and scientific reproduction.
- [`Open-Market-Notes`](https://github.com/VolMax-Studio/Open-Market-Notes): reproducible descriptive baselines of public electricity-market telemetry.

---

**Ivan Nestorov** · VolMax Studio Lab d.o.o. · Serbia · Decades of hands-on industrial electrical experience
[ORCID 0009-0006-7940-9539](https://orcid.org/0009-0006-7940-9539) · volmax.core@gmail.com · [www.volmax-studio.rs](https://www.volmax-studio.rs)
