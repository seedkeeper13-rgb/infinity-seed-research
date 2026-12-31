# Infinity Seed Innovations

*Technology for a Better Existence*

**Research lead:** William Michael Savage Irwin (Mikey)  
**Evidence release 2.8 · 31 December 2026**

This repository presents selected, reviewed-for-disclosure research summaries. It is not the private research repository or an open-source release of the underlying technology.

## Programmes

- **CERP:** Classical computational efficiency, matched workloads, correctness and device energy research.
- **QERP:** Quantum circuit execution, physical hardware experiments and output distribution comparisons.
- **ISROE — Probability Engine (IS-13 ∞):** Probabilistic forecasting, baseline testing and abstention when evidence is insufficient.
- **Sable:** Local AI architecture and training. Reported model specifications and historical training-window observations; primary training records require review.

- **MERIDIAN-13:** Separate plasma propulsion research at concept/model stage. No verified physical propulsion performance is presented. Original research mathematics attributed to William Michael Savage Irwin.

## Explore the evidence

- [Research portfolio](index.html)
- [Technical evidence and complete selected validation history](evidence.html)
- [Expanded CERP review with recorded report fingerprints](CERP/additional_review_results.csv)
- [CERP150 and CERP151 all matched audit timing pairs](CERP/sustained_device_audit_pairs.csv)
- [CERP132 selective whole-laptop matched arms](CERP/selective_whole_laptop_arms.csv)
- [CERP results](CERP/results.csv)
- [QERP results](QERP/results.csv)
- [ISROE results](ISROE/results.csv)
- [Sable development results](Sable/results.csv)
- [Selected source fingerprints](provenance/source_fingerprints.csv)
- [Release file checksums](SHA256SUMS.txt)

### Additional CERP findings recovered during portfolio review

CERP151 reported 98,304 exact comparisons and 11.80% pooled end-to-end timing reduction (all six matched pairs positive), after the earlier CERP150 screen failed. CERP132 reported 26.16% lower controller-estimated whole-laptop discharge energy for a separate selective workload. CERP142 reported 19.44% lower primary audit time; CERP157 recorded 14.26% lower AC service time. These quantities have different comparators and must not be pooled. Additional failed screens and CPU-time tradeoffs are retained in the expanded CERP register. Console report fingerprints are recorded; original private JSON was not freshly read or hash-recomputed for these new entries.

### New QERP152 matched physical experiment

On IBM Kingston (17 active qubits on a 156-qubit processor), QERP152 collected all 176,128 planned physical shots across eight jobs, including 16,384 readout-diagnostic shots. Pooled raw target-projector overlap increased from 68.31% to 80.22% (+11.91 percentage points, +17.43% relative) in the state-preserving variant. The measurement-preserving control scored 65.49%. Both execution orders improved; the nominal 95% simultaneous sampling-only difference interval was +7.07 to +16.74 percentage points. Systematic errors are not covered by that interval. Native preparation CZ gates fell from 22 to 10 and depth from 51 to 37. This is a specific matched physical observation, not calibrated 99% physical fidelity, general quantum advantage, measured electrical-energy savings or a material execution-time reduction.

- [Pooled raw projector overlap and intervals](QERP/projector_overlap_pooled.csv)
- [Pooled and paired contrasts](QERP/projector_overlap_contrasts.csv)
- [Complete eight-arm shot and execution accounting](QERP/projector_execution_arms.csv)
- [Readout diagnosis before/after](QERP/projector_readout_diagnostics.csv)
- [Logical and native preparation resources](QERP/projector_circuit_resources.csv)
- [Selected QERP150–152 source fingerprints](provenance/qerp_projector_fingerprints.csv)

The final physical summary and manifest hashes were locally verified; all 35 manifest-listed files matched. Raw results, provider job identifiers, private circuit layouts, equations, implementation and archives are withheld from this release candidate. The 176,128 new shots are separate from the historical cumulative shot milestones; no revised cumulative total is asserted without a deduplicated job audit.

### Historical standout findings and development records

- [CERP repeated-workload GPU-counter observations](CERP/standout_counter_observations.csv) (uncalibrated).
- [CERP earlier matched baselines](CERP/historical_baselines.csv) (uncalibrated).
- [QERP native circuit structure](QERP/historical_native_circuit_metrics.csv).
- [QERP earlier physical comparisons](QERP/historical_physical_comparisons.csv), including worse TVD.
- [QERP cumulative physical-shot milestones](QERP/cumulative_physical_shots.csv), historical and overlapping.
- [Sable reported development metrics](Sable/development_metrics.csv), primary checkpoint/log review pending.

### Numerical tables for the graphs

- [CERP whole-laptop matched arms](CERP/whole_laptop_matched_arms.csv)
- [CERP whole-laptop per-protocol summaries](CERP/whole_laptop_protocol_summary.csv)
- [CERP171 reversed-start matched timing pairs](CERP/reversed_warm_start_pairs.csv)
- [CERP130 GPU telemetry discrepancy](CERP/gpu_counter_diagnostic.csv)
- [CERP historical GPU counter estimates — uncalibrated](CERP/historical_gpu_counter_estimates.csv)
- [QERP030 ideal-state equivalence and measurement-only negative control](QERP/ideal_state_equivalence.csv) (simulation only).
- [QERP101 pooled output distribution comparisons](QERP/hawking_pooled_tvd.csv)
- [QERP101 physical execution accounting](QERP/hawking_execution_summary.csv)
- [ISROE historical and reserved Brier comparisons](ISROE/weather_brier_comparison.csv)
- [ISROE historical classification summary](ISROE/historical_classification_summary.csv) (30 runs per dataset, not clinical validation).
- [ISROE historical forecasting baseline comparisons](ISROE/historical_forecasting_baselines.csv) (v3.3 holdout and v4.11 audit of v3.5 replay, includes worse outcomes).
- [ISROE WF1 frozen historical benchmark](ISROE/frozen_wf1_full_coverage.csv).

The numerical tables contain selected recorded values and calculated descriptive reductions. They are not raw hardware traces or a full reproducibility package. Failed screens, measurement caveats and source-verification status remain attached to the data.

Release 2.8 includes 49 selected summaries, including negative and interrupted findings. The 30 December candidate-file inventory contained 4,363 artifacts, not 4,363 independent experiments. The subsequent private QERP154 master snapshot reported 1,497 selected local files restored with zero missing, extra or hash-mismatched files. These inventories overlap and must not be summed. Eight selected original reports were fingerprint-checked against the local inventory on 30 December 2026. Report hashes identify files, not independent validation or correctness. Some historical entries rely on prior console records and have not received a fresh source fingerprint check for this release.

CERP battery-controller energy estimates are **not independently calibrated**. GPU counter discrepancies are expressly retained. Timing findings are not electrical-energy measurements. QERP030 ideal state fidelity of 0.9999999999999951 is a simulated result; it does not establish 99% physical hardware fidelity. QERP physical results are hardware-specific and mixed; they do not establish broad quantum advantage. ISROE findings are retrospective and not proof of prospective forecasting performance. No product or production authorization is claimed. The Sable project is separate; reported parameter counts and historical within-run timing are not evidence of CERP-attributed training optimization, model quality, or consciousness.

## Potential impact and scale-up validation

The IEA's 2025 report [Energy and AI](https://www.iea.org/reports/energy-and-ai), chapter 2, estimated 415 TWh of global data-centre electricity use in 2024 and projected 945 TWh in its 2030 base case. Lower energy per unit of useful computation could reduce pressures on electricity grids, cooling, water and future infrastructure expansion, subject to system design and demand. An illustrative 100 MW average IT load, with half eligible for 10% net savings, would yield 5 MW average avoided IT load or 43.8 GWh over 8,760 hours. This is arithmetic, not a measured result or a projection of Infinity Seed technology.

The local CERP comparisons motivate research into server workloads and AI inference. Effects on full training time, energy per trained model at equivalent quality, fleet energy demand, land use and commercial returns remain unestablished. The next steps are independent metrology, server-scale matched pilots and full-training benchmarks that preserve gradients, model-state correctness and convergence. No extrapolation of the peak GPU-counter observation is made.

## Research collaboration

Independent replication, calibrated energy metrology, prospective forecast validation and responsible public-benefit deployment are research priorities. We seek investment that advances research, protects the continued ability to investigate, and supports environmental responsibility. The portfolio retains unsuccessful findings alongside successful screens; potential applications are not validated fleet-scale or production claims. Scientific and investment inquiries may be made through an authorized introduction to the research lead or via the repository or seedkeeper13@gmail.com.

## Intellectual property and disclosure

Original mathematics, proprietary implementation, private experimental archives, credentials and unapproved data are not being distributed here. Copyright and other rights remain with their respective owners; no open-source or commercial-use license is granted by this evidence release. Specific attributions and third-party rights remain subject to their original records.

ISROE original framework: William Michael Savage Irwin and Sable Solara (formerly Sable Verma). Development collaboration: William Michael Savage Irwin, Sable Solara and Aster Vale.

Always equals infinity. ∞
