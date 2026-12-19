# Reproducibility map

All executable paths on this page are planned. They describe the intended role of each future script; the scripts themselves have not yet been published.

## Decomposition

**Planned file:** `src/radima.py`

- Input: a sampled time series and the decomposition configuration.
- Role: apply the RADIMA formulation described in the manuscript.
- Output: extracted contributions, remaining unexplained information, and decomposition metadata.

## Semi-synthetic benchmark

**Planned file:** `experiments/semisynthetic/build_benchmark.py`

- Input: identified real vibration recordings and the benchmark generation configuration.
- Role: construct observations with persistent and transient reference structures.
- Output: observed signals, reference components, temporal activation intervals, and generation metadata, including random seeds when applicable.

**Planned file:** `experiments/semisynthetic/evaluate_decomposition.py`

- Input: the benchmark, its reference structures, and method configurations.
- Role: run RADIMA and the comparison methods, including VMD and CEEMDAN; evaluate recovery, localization, and runtime using the manuscript protocol.
- Output: metric tables, component assignments, estimated components, and comparison figures.

## Forecasting

**Planned file:** `experiments/forecasting/run_etth1.py`

- Input: ETTh1, the data-processing protocol, and model/decomposition settings.
- Role: compare original inputs with the RADIMA representations for the manuscript's forecasting horizons.
- Output: metrics, validation histories, real and predicted values, and run metadata for Ridge and iTransformer.

**Planned file:** `experiments/forecasting/run_univariate.py`

- Input: Sunspots, Germany electricity consumption, and Electric Production data, with the configurations for each series, model, and horizon.
- Role: reproduce the univariate comparisons using the same origins and evaluation rules within each experiment.
- Output: per-series and per-horizon metrics, predictions, histories, and comparison tables.

## Seismic application

**Planned file:** `experiments/seismic/run_seismic.py`

- Input: the seismic sections, available geophysical processing references, and sampling metadata.
- Role: apply RADIMA and compare the extracted and removed contents with the corresponding references.
- Output: reconstructed sections, removed contents, numerical comparisons, and spatial/temporal and spectral figures.

## Report generation

**Planned file:** `results/export_results.py`

- Input: saved experiment outputs and their metadata.
- Role: generate tables and figures from identified runs.
- Output: reproduction tables, figures, and links to the configurations and outputs used in each result.

The released configuration files will document preprocessing, data partitions, parameter selection, evaluation origins, metrics, and any transformations used only for visualization. The code release will specify exact filenames and commands.

## External datasets

**Status: preparation instructions planned. No external dataset files are included yet.**

The experimental documentation will identify the sources and preparation steps for:

- Paderborn bearing vibration recordings used to construct the semi-synthetic benchmark;
- ETTh1;
- Sunspots;
- Germany daily electricity consumption;
- Electric Production;
- seismic sections and their available geophysical processing references.

The release will distinguish files distributed with the reproducibility materials from inputs obtained separately. Dataset versions, selected fields, preprocessing steps, and sampling information will be recorded with each experiment.

## Experimental configurations

**Status: configuration files planned.**

The reproducibility release will provide the configurations associated with the manuscript experiments. They will identify input data versions, preprocessing, partitions, decomposition settings, model settings, random seeds, parameter-selection rules, and evaluation metrics.

Dependency versions and the execution environment will be documented with the code release. This preview does not contain executable configurations or installation requirements.
