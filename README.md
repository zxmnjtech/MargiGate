# MargiGate experimental data

Actor-level counts and measurements for audio-visual emotion recognition under local speech and video degradation. The first archive is sufficient to recompute the main scores, paired intervals and ranking times from the fitted models' outputs. The visual fallback counts by partition are provided below.

| Download | Contents |
|---|---|
| [experiment_data.zip](experiment_data.zip) | 89 files including numerical arrays, reference results, intervention scores, timing measurements and fitted parameters |
| [evaluation_inputs.zip](evaluation_inputs.zip) | 40 fold-level prediction files for the gate and relevance comparisons |
| [supporting_data.zip](supporting_data.zip) | 15 files with earlier case studies, subgroup comparisons and fitted gate weights |

The packages contain experimental data and metadata. Obtain recordings from [CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D) and [RAVDESS](https://doi.org/10.5281/zenodo.1188976) for any new training or inference. Paths below refer to the extracted first archive unless stated otherwise. NPZ entries are named arrays. Array positions start at zero. Use unrounded values until the final display.

## Design and labels

| Field | Order or interpretation |
|---|---|
| Protocol | `held` = CREMA-D out of fold (55 actors, 4,485 clips), `rav` = transfer to RAVDESS (24 actors, 1,056 clips), `native` = RAVDESS out of fold |
| Blur | `medium` = Gaussian, `horizontal` = horizontal motion |
| Partition | Reference, A, B. Each reuses the same actors in a different five-fold assignment. |
| Fit | One stratum pools out-of-fold predictions for `held` and `native`. Transfer keeps five source fits separate. |
| Seed | 17, 29, 43 |
| Speech edit | 0 = 12 dB attenuation. 1 = additive noise calibrated to 10 dB SNR over the full utterance before selecting the affected cells. Each view receives one edit. |
| Emotion | Anger, disgust, fear, happiness, neutral, sadness. CREMA-D codes ANG, DIS, FEA, HAP, NEU, SAD correspond to RAVDESS codes 05, 07, 06, 03, 01, 04. |

In `AxVy`, x and y count affected speech and video cells on an eight-cell timeline. The layout axis is **A1V3, A2V2, A3V1 disjoint**, followed by **A1V3, A2V2, A3V1 with one shared cell**. The respective placement counts are 30, 30, 30, 18, 12 and 18. See `protocol/placements.csv` for one-based starts and zero-based bank indices. Each clip supplies 138 placements per speech edit. A presentation counts a recording under one placement, speech edit, blur, fit and seed in a partition.

## Recognition and dynamic fusion

In each `data/recognition_<protocol>_<blur>.npz`, the axes of `counts` are **partition, layout, actor, fit, seed, speech edit, method, emotion, statistic**. The last two entries are true support plus predicted support, then true positives. The shapes are 3 × 6 × 55 × 1 × 3 × 2 × 15 × 6 × 2 for the source and 3 × 6 × 24 × 5 × 3 × 2 × 15 × 6 × 2 for transfer.

| Indices | Methods in order |
|---|---|
| 0–3 | Vision only, equal fusion, QMF-AV8, fixed per class |
| 4–6 | Attention shared (AS), attention class-specific (AC), marginal shared (ES) |
| 7–9 | Singleton input, F5 input, MargiGate-8 (M8 or EC) |
| 10–12 | M8 plus calibrated mixer, then visual fallback, then speech re-entry, cumulatively |
| 13–14 | Equal plus fallback, QMF-AV8 plus fallback |

1. Sum both statistics **over actors first** in each remaining stratum. Class F1 in percent equals 200 times the pooled true positives divided by the larger of one and the pooled support sum. Take the arithmetic mean over six emotions.
2. For Tables 1 and 3, average equally over edits, seeds, fits, layouts and partitions within each protocol and blur. Compare methods 0–9 with `reference/table1.csv` and 9–14 with `reference/table3.csv`. Indices 7 and 8 change the gate input and retain the eight-readout update. Separately fitted classifiers are in `recognition/results.csv`.
3. For Fig. 3, subtract AC (5) from EC (9) in percentage points and keep the six layouts separate. Match `reference/figure3.csv` by protocol, blur, layout and `overlap_cells`, since CSV row order differs from the array. Average the six points for `reference/ec_minus_ac.csv`. Averaging the two blur means gives +0.4668 points on CREMA-D and +0.8124 in transfer. See `audio/gate_edits.csv` for the two speech edits separately.

### Full visual fallback

These are counts of presentations with the visual coefficient equal to one **before speech re-entry**, per blur. The acoustic decision yields the same counts under both blurs. Each partition cell gives the numerator for the common per-partition denominator. The final column sums numerators and denominators across the three partitions.

| Protocol and input | Per partition | Reference | A | B | All three |
|---|---:|---:|---:|---:|---:|
| CREMA-D edited | 3,713,580 | 5,238 | 7,326 | 5,178 | 17,742 / 11,140,740 (0.16%) |
| CREMA-D intact | 13,455 | 15 | 27 | 15 | 57 / 40,365 (0.14%) |
| Transfer edited | 4,371,840 | 3,880,302 | 3,964,500 | 3,941,904 | 11,786,706 / 13,115,520 (89.87%) |
| Transfer intact | 15,840 | 15,189 | 15,519 | 15,507 | 46,215 / 47,520 (97.25%) |

Multiply clips by fits and seeds for each intact denominator, then by 138 placements and two speech edits for edited inputs. The table supplies the partition counts directly. The separate reference-only check in `diagnostics/fallback_audit.csv` reports 3,880,302 / 4,371,840 = 88.76% for edited transfer, one row per method. Full fallback is a routing event. Prediction agreement can also occur at lower visual weights.

## Joint explanations

**Eligibility.** For the reference rows in `reference/coverage.csv`, select `protocol=all`, `blur=all`, `partition=reference`. Across both blurs and all three protocols, 6,531,984 of 17,919,576 presentations activate all three corrections (36.45%). A1V3 contributes 6,232,896 of these eligible presentations (95.42%). These counts include repeated edits and model fits. Count each presentation once before testing the three withdrawal strengths.

**Table 2.** In `data/withdrawal.npz`, each protocol and blur key has a `_n` array with axes **actor, layout, fit, seed, speech edit** and a `_sums` array with three additional axes.

| Extra axis | Order |
|---|---|
| Withdrawal | 25%, 50%, 75% |
| Metric | Two-step absolute displacement of the original top-two margin (AOPC₂), single hit, pair hit |
| Ranking | E8, G6, B6, P8, Pair, First, S8, Shuffle, X8 |

Sum scores and eligible counts separately over actors. Divide each score sum by its matching count before averaging equally over fits, seeds, speech edits, layouts and strengths. Multiply displacement by 1,000 and hit rates by 100. Compare S8 (6), X8 (8) and B6 (2) with `reference/table2.csv`. B6 selects an order at full withdrawal. The hindsight ceiling in `reference/hindsight.csv` uses observed partial-withdrawal outcomes.

For the last column, `data/meanpair.npz` gives pooled-interaction displacement sums for each key, with a final strength axis. Use the same counts and averaging as X8. Subtract pooled X8 from X8 and check the `all` rows of `reference/pair_ablation.csv`. The gap closed relative to S8 uses a different denominator and equals 100 × (X8 − S8) / (B6 − S8).

**Three-partition replication.** In `stability/actors.npz` the axes are **partition, actor, layout, fit, seed, speech edit, statistic**. Each row stores the eligible count, three X8 sums and three pooled X8 sums in increasing strength order. Apply the same actor pooling and equal weighting, then average partitions. Compute 100 × (X8 − pooled X8) / pooled X8 from these means. The six `All` rows in `stability/relative_gains.csv` give 0.98–1.63% relative gains in displacement.

**Fig. 4.** In `case/orders.csv`, maximize each of the `pooled` and `X8` columns over the six orders. For recording 1007_ITS_ANG_XX, the choices are cell 3 then 2 and cell 2 then 3, respectively. Compare their observed displacements in `case/paths.csv` after scaling by 1,000. The win rates in `case/win_rates.csv` use all 55,365 presentations with different first choices.

## Paired uncertainty

Use 3,000 paired actor draws conditional on the fitted models. For each corpus of N actors, generate one matrix of 3,000 multinomial multiplicity rows using NumPy PCG64 with N trials and N equal probabilities of 1/N. Keep actor order as stored. Reuse each row across the methods, layouts, blurs, fits, seeds and partitions of the same corpus. Both RAVDESS protocols share draws. Weight actor counts and sums by the multiplicities before taking ratios.

| Calculation | CREMA-D seed | RAVDESS seed | Simultaneous family size |
|---|---:|---:|---:|
| Table 1, EC minus AC | 20261208 | 20261209 | 4 six-layout means |
| Fig. 3, EC minus AC | 20261208 | 20261209 | 24 layout effects |
| Table 2, X8 minus pooled X8 | 20261209 | 20261208 | 12 effects across six settings and two layout groups (all layouts and A1V3 only) |

For each contrast, estimate its sample standard deviation across the 3,000 draws. In each draw, subtract each contrast's observed value and divide by its own standard deviation. Take the largest absolute standardized deviation across the family. Use the 95th percentile of these 3,000 maxima with linear interpolation. Each simultaneous 95% interval equals the observed contrast plus or minus that critical value times its standard deviation.

## Ranking time

In `timing66/times.npz`, `times` has axes **case, repetition, method** in microseconds. Columns along the last axis are X8, I8, B6. Pool the first three repetitions across 10,800 cases for the CUDA graph medians of 55.5, 67.0 and 75.3 µs. The fourth repetition is eager execution. See `timing66/summary.csv` and `timing66/hardware.json`. Timing starts with recognition outputs on the GPU and covers order selection only.

## Companion archives

In `evaluation_inputs.zip`, fold files contain recording IDs, actors, labels, seeds and 277 views. Each `layout` row gives the speech length, placement bank index, layout index and edit code (1 attenuation, 2 noise). The last view is intact. The earlier `gate_factorial` predictions have axes view, seed, arm and recording. Arms A–D cross quality or evidence inputs with shared or class-specific outputs. The matched attention experiment uses the recognition arrays in the first archive. The `rgs_comparison` predictions have axes view, seed and recording.

In `supporting_data.zip`, `cases/` holds additional case studies, `gate_factorial/` and `rgs_comparison/` contain paired results, `strong_readout/` contains subgroup scores and `weights/` contains fitted gate parameters for five folds.

## SHA-256

```
a79e436d582542bf35bc37721aac579c5d777a5ae1776c8a9c47a9fd4bd0bf1a  evaluation_inputs.zip
ba8da137e1030836c5a7706d1634a9da27b63f2e1cc69c5084a6242f80479230  experiment_data.zip
05bab5f65abe4a24bd8a8bbe6fc0b6fb162ae30f56b8d622ef08f73bc75451fc  supporting_data.zip
```
