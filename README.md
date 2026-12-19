# Sazonalidade Transitória em Séries Temporais: Um Modelo Estrutural e uma Decomposição Morfológica Adaptativa por Regiões de Convergência

**RADIMA — companion repository for reproducibility materials**

This repository is being prepared to host the code, semi-synthetic benchmark, experimental configurations, and reproduction materials associated with the manuscript above.

**Authors:** Maurício Morais Almeida, João Dallyson Sousa de Almeida, and Geraldo Braz Júnior.

> **Current status: documentation preview.** The public contents currently describe the planned release. The RADIMA implementation, experiment scripts, semi-synthetic data files, and numerical results have not yet been released here. A preprint link will be added after the manuscript is publicly posted.

## Research scope

The study investigates a structural view of time series in which persistent and transient contributions are characterized by their temporal support and morphology. RADIMA provides an adaptive morphological decomposition, while information not explained by the extracted components remains explicitly represented.

The reproducibility materials cover three experimental settings:

- **Semi-synthetic vibration signals:** construction and evaluation of signals with known persistent and transient reference structures, based on real Paderborn vibration recordings.
- **Time-series forecasting:** comparisons between original inputs and RADIMA-based representations using Ridge and iTransformer, on ETTh1 and univariate benchmarks.
- **Seismic signal recovery:** comparison between RADIMA outputs and sections produced by conventional geophysical processing.

## Availability

| Material | Current status | Location |
| --- | --- | --- |
| Project presentation and release plan | Available | This page and [release plan](RELEASE_PLAN.md) |
| Description of planned scripts | Available | [Reproducibility map](REPRODUCIBILITY.md) |
| RADIMA implementation | Planned | [Implementation plan](REPRODUCIBILITY.md#decomposition) |
| Semi-synthetic benchmark and references | Planned | [Benchmark plan](REPRODUCIBILITY.md#semi-synthetic-benchmark) |
| Semi-synthetic experiments | Planned | [Experiment plan](REPRODUCIBILITY.md#semi-synthetic-benchmark) |
| Forecasting experiments | Planned | [Experiment plan](REPRODUCIBILITY.md#forecasting) |
| Seismic experiments | Planned | [Experiment plan](REPRODUCIBILITY.md#seismic-application) |
| Configurations, dependencies, and random seeds | Planned | [Configuration plan](REPRODUCIBILITY.md#experimental-configurations) |
| Reproduction tables, figures, and saved predictions | Planned | [Output plan](REPRODUCIBILITY.md#report-generation) |

No executable entry point or released software version is available in this documentation preview. Installation and execution instructions will accompany the code release.

## Planned scripts

The paths below describe the intended public organization. They are **planned files**, not implementations included in the current snapshot.

| Planned file | Purpose |
| --- | --- |
| `src/radima.py` | RADIMA decomposition and its configuration interface; return the extracted contributions and the remaining unexplained information. |
| `experiments/semisynthetic/build_benchmark.py` | Construct the semi-synthetic benchmark and save observations, reference components, activation intervals, and generation metadata. |
| `experiments/semisynthetic/evaluate_decomposition.py` | Evaluate structural recovery, temporal localization, and decomposition runtime for RADIMA and the comparison methods. |
| `experiments/forecasting/run_etth1.py` | Reproduce the ETTh1 forecasting protocol with original and decomposed representations. |
| `experiments/forecasting/run_univariate.py` | Reproduce the Sunspots, Germany electricity consumption, and Electric Production experiments with Ridge and iTransformer. |
| `experiments/seismic/run_seismic.py` | Load seismic sections and their processing references, apply RADIMA, and export the comparisons. |
| `results/export_results.py` | Build the reported tables and figures from saved experiment outputs. |

Further details are listed in the [reproducibility map](REPRODUCIBILITY.md). Public filenames will be finalized with the implementation release.

## Data organization

The semi-synthetic release will identify the source recordings and preserve the reference structures used to construct each observation. The external-data documentation will identify the sources and preparation steps for the forecasting and seismic experiments.

- [Semi-synthetic benchmark](REPRODUCIBILITY.md#semi-synthetic-benchmark)
- [External datasets and preparation](REPRODUCIBILITY.md#external-datasets)

## Release updates

Implementation and data availability will be updated in this repository. The release will identify the exact code version, experimental configurations, dependencies, and data versions needed to reproduce the associated manuscript results.

The preprint citation and link will be added when available. No paper PDF is included in this repository preview.
