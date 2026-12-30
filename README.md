# MargiGate experimental data

Actor-level measurements, evaluation inputs and results for audio-visual emotion recognition on CREMA-D and RAVDESS. The six degradation layouts combine local speech attenuation or noise with Gaussian or horizontal motion blur.

| Data | Contents |
|---|---|
| [experiment_data.zip](experiment_data.zip) | 89 files with measurements, model outputs, intervention results, timing data and fitted parameters |
| [evaluation_inputs.zip](evaluation_inputs.zip) | 40 NPZ files with fold-level inputs for the gate and relevance comparisons |
| [supporting_data.zip](supporting_data.zip) | 15 files with case-level scores, paired comparisons, subgroup results and gate weights for five folds |

The packages contain numeric data and metadata. Recording IDs and actor codes refer to [CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D) and [RAVDESS](https://doi.org/10.5281/zenodo.1188976). Obtain the original recordings from the dataset providers.

## Inside experiment_data.zip

- `reference/` contains aggregate scores, baseline contrasts and explanation results. Macro-F1 is expressed as a percentage and absolute changes in percentage points.
- `recognition/`, `statistics/` and `stability/` contain actor counts, sensitivity checks and results across actor partitions.
- `audio/` and `protocol/` contain speech degradation measurements, calibration values and segment placements.
- `case/` contains the anger–neutral example, withdrawal orders and win rates. `ordering/` and `interpolation/` compare attribution rules.
- `timing66/` contains runtime measurements and device metadata. `legacy/` contains earlier case selection data and fitted weights.

## Evaluation inputs and supporting data

- In `evaluation_inputs.zip`, `held` denotes held-out CREMA-D actors and `rav` denotes transfer to RAVDESS. The filenames use `medium` for Gaussian blur and `horizontal` for motion blur.
- In `supporting_data.zip`, `cases/` contains candidate quality, subset scores and case metadata. The `gate_factorial/` and `rgs_comparison/` directories contain paired comparisons. Stratified results are in `strong_readout/` and fitted gate parameters in `weights/`.

## SHA-256

```
a79e436d582542bf35bc37721aac579c5d777a5ae1776c8a9c47a9fd4bd0bf1a  evaluation_inputs.zip
ba8da137e1030836c5a7706d1634a9da27b63f2e1cc69c5084a6242f80479230  experiment_data.zip
05bab5f65abe4a24bd8a8bbe6fc0b6fb162ae30f56b8d622ef08f73bc75451fc  supporting_data.zip
```
