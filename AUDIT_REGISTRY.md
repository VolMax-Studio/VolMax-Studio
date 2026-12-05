# Audit Registry

This registry preserves the detailed public audit record previously shown on the VolMax Studio Lab profile page.

## Asset audits

Five asset audits against public settlement and market telemetry. Rules were preregistered; raw-data provenance is pinned by SHA-256; each record links to the archived artifact or current repository.

| Asset | Claim under test | Verdict | Record |
|---|---|---|---|
| **Bat Cave BESS** — 100 MW / 100 MWh (ERCOT, US-TX) | 100 MW active power | **Not Demonstrated** — peak observed 72.61 MW | [10.5281/zenodo.21401795](https://doi.org/10.5281/zenodo.21401795) |
| **Bat Cave BESS** | 100 MWh energy capacity | **Not Demonstrated** — largest continuous discharge 58.0 MWh | [10.5281/zenodo.21401795](https://doi.org/10.5281/zenodo.21401795) |
| **Bat Cave BESS** | SoC telemetry consistency | **Inconsistent** per frozen rule; field definition **Deferred** | [10.5281/zenodo.21401795](https://doi.org/10.5281/zenodo.21401795) |
| **esVolta Anole ESS** — 240 MW / 480 MWh (ERCOT, US-TX) | 240 MW active power | **Demonstrated** | [10.5281/zenodo.21304135](https://doi.org/10.5281/zenodo.21304135) |
| **esVolta Anole ESS** | 480 MWh energy capacity | **Demonstrated** | [10.5281/zenodo.21304135](https://doi.org/10.5281/zenodo.21304135) |
| **esVolta Anole ESS** | SoC telemetry consistency | **Inconsistent** per frozen rule; field semantics **Deferred** | [10.5281/zenodo.21304135](https://doi.org/10.5281/zenodo.21304135) |
| **Pillswood BESS** — 98 MW / 196 MWh (Elexon, GB) | 98 MW active power | **Demonstrated** | [repository](https://github.com/VolMax-Studio/volmax-gb-bess-audit) |
| **Pillswood BESS** | 196 MWh energy capacity | **Verified with Limitations** (bounded) | [repository](https://github.com/VolMax-Studio/volmax-gb-bess-audit) |
| **ECO STOR Bollingstedt** — 103.5 MW (DE) | Physical grid limits | **Verified with Limitations** — 180 deviations, 0.47% of intervals | [10.5281/zenodo.21135861](https://doi.org/10.5281/zenodo.21135861) |
| **ECO STOR Bollingstedt** | Regime shift, July 2025 | **Verified with Limitations** — changepoint 5 July 2025 | [10.5281/zenodo.21135861](https://doi.org/10.5281/zenodo.21135861) |
| **AEMO NEM fleet** — 16 units ≥50 MW (AU) | 5-minute dispatch conformance | **Verified with Limitations** | [10.5281/zenodo.21190093](https://doi.org/10.5281/zenodo.21190093) |

### Pillswood archive note

The archived record is v1.0 (July 2026); the repository is at v2.4 and carries subsequent L0 corrections. The repository is the current state; the archive is the timestamped original. Both are public.

## Market measurement

These are descriptive baselines of public electricity markets. They pass no verdict on any operator or asset.

| # | Market | Measure | Record |
|---|---|---|---|
| 001 | AEMO NEM | Scarcity duration baseline, 13 months | [10.5281/zenodo.21693239](https://doi.org/10.5281/zenodo.21693239) |
| 002 | ERCOT | Scarcity duration baseline, 13 months | [10.5281/zenodo.21693245](https://doi.org/10.5281/zenodo.21693245) |
| 003 | ENTSO-E | Imbalance price duration baseline, 6 zones | [10.5281/zenodo.21693254](https://doi.org/10.5281/zenodo.21693254) |
| 004 | GB (Elexon BMRS) | BESS duration baseline, 13 months | [10.5281/zenodo.21693262](https://doi.org/10.5281/zenodo.21693262) |
| 005 | ENTSO-E | Cross-border physical flow dynamics | [10.5281/zenodo.21693276](https://doi.org/10.5281/zenodo.21693276) |

## Verdict vocabulary

**Demonstrated · Verified · Verified with Limitations · Inconsistent · Not Demonstrated · Not Verified · Deferred · Unfalsifiable-as-Stated**

The vocabulary is defined by the protocol rather than selected ad hoc per report.


## Technical studies and public showcases — December 2026

Public releases from the November–December research cycle; these are not client engagements or certifications. The dispositions below describe the tested scope, not general correctness. Review provenance is distinguished from the scientific outcome. Internal adversarial review means a separate review within VolMax (including AI-assisted review), not an external or peer review. A public showcase does not imply the full private research pipeline is available for reproduction.

| Study / public release | Scope and outcome | Review provenance / limitations |
|---|---|---|
| [Energy Model Assurance v1.0.0](https://github.com/VolMax-Studio/volmax-energy-model-assurance/releases/tag/v1.0.0) | OpenModelica synthetic analytical qualification: Verified. PySAM historical execution integrity: Verified with Limitations; numerical qualification: Fail (non-finite metrics). Bounded normalization hypothesis supported; financial modelling: Abstain. | Separate review of retained exports and analytical reference; no simulator rerun by that review. No upstream defect or real-system validation established. |
| [libmodbus Assurance v1.0.0](https://github.com/VolMax-Studio/volmax-libmodbus-assurance-showcase/releases/tag/v1.0.0) | Bounded properties and runtime checks supported in the stated safe domain; a concrete API precondition boundary characterized. | Internal adversarial review: Verified with Limitations. No general library safety or vulnerability verdict. |
| [FlexMeasures Resolution v1.0.0](https://github.com/VolMax-Studio/volmax-flexmeasures-resolution-showcase/releases/tag/v1.0.0) | Synthetic power-to-energy conversion returned 2, 4 or 32 kWh against 8 kWh reference under differing resolutions. | Internal adversarial review: Verified with Limitations; upstream confirmation and production impact not established. |
| [OpenEMS OCPP Sample Admission v1.0.0](https://github.com/VolMax-Studio/volmax-openems-ocpp-sample-admission-showcase/releases/tag/v1.0.0) | Observed late-sample reference replacement in the tested EVCS configuration without Power.Active.Import. Alternative sample-admission policy is not an upstream requirement. | Internal review of archived evidence: Verified with Limitations (bounded); no independent execution by reviewer or physical behaviour established. |
| [Grid Witness v1.0.0](https://github.com/VolMax-Studio/volmax-grid-witness-showcase/releases/tag/v1.0.0) | Descriptive EPFL, AEMO and M5BAT measurements; contractual compliance: Abstain. | Exploratory S0, not independently reviewed. |
| [Battery Early Observability v1.0.0](https://github.com/VolMax-Studio/volmax-battery-early-observability-showcase/releases/tag/v1.0.0) | Correct sustained time-local signals: 1/6 and 0/5 in different stricter selected pools; tested Severson risk indicators showed no stable advantage over the control. | Post-exposure exploratory, no independent review; no prospective or population-level claim. |
| [Bipolar Pulse v1.0.1](https://github.com/VolMax-Studio/bipolar-pulse-evidence-assurance/releases/tag/v1.0.1) | Exact E1 collision on a fixed DEV pair and bounded ambiguity findings. v1.0.1 is documentation-only, no scientific changes. | Internal scientific review: Pass with Limitations. Public examples and aggregate consistency checks are not a full research rerun. |
| [COMTRADE Evidence v1.0.0](https://github.com/VolMax-Studio/volmax-comtrade-evidence-showcase/releases/tag/v1.0.0) | RMS/Parseval agreement on 30 channels; steady-state THD-F reported on 12, Abstain on 18 under the study criterion. | Exploratory S0, not independently reviewed. Synthetic and real records separated; no instrument calibration or certification. |
| [PyPSA Store Weightings v1.0.0](https://github.com/VolMax-Studio/volmax-pypsa-store-weightings-showcase/releases/tag/v1.0.0) | v1.4.0: power-to-energy and weighting separation controls passed; idle standing-loss result differs from analytical four-hour reference depending on partition. | Exploratory S0. Internal adversarial review reproduced numbers; final independent disposition not recorded. Known upstream initial-state convention acknowledged. |
| [Seven Energy Software Systems v1.0.0](https://github.com/VolMax-Studio/volmax-energy-software-assurance-showcase/releases/tag/v1.0.0) | Seven synthetic offline studies. Tested failure hypotheses not established; gridstatus returned market-data impact not established. | Exploratory S0; internal adversarial review including follow-up where applicable. No external or peer review. |

### Seven-system consolidated study: individual outcomes

The individual public cases are linked below the table. All are bounded to the pinned version and synthetic offline inputs.

| Case | Outcome |
|---|---|
| oemof.solph v0.6.5 | Not Demonstrated — numerical consistency of storage energy balance. |
| Calliope 0.7.0 (+8 commits) | Not Demonstrated — numerical consistency of time aggregation. |
| ETHOS.TSAM develop c053654 | Not Demonstrated — numerical consistency and documented behaviour. |
| Battery Data Format 0.2.0 | Not Demonstrated — documented timestamp rebasing behaviour. |
| cellpy master 2b92ee4 | Not Demonstrated — documented capacity-reset heuristic. |
| gridstatus 0.37.0 (+ commits) | Returned market-data impact not established; offline date-range checks only. |
| pySunSpec2 v1.3.7 | Not Demonstrated — documented fallback behaviour. |

See the [seven case summaries](https://github.com/VolMax-Studio/volmax-energy-software-assurance-showcase/tree/v1.0.0/cases) for the exact pins, controls and limitations.
