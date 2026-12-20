# Manual Occlusion Annotation and Statistical Analysis of Video Anomaly Data

This repository contains the Kaggle notebook `fork-of-se601-exp2.ipynb`. It continues the UCSD Ped2 visual–behavioural analysis workflow by preparing a balanced manual-annotation sample, supporting image-based annotation, and analysing the relationship between manually identified occlusion and reconstruction error.

The notebook covers annotation preparation and validation, descriptive statistics, non-parametric tests, regression models, and a range of robustness and sensitivity analyses at the pedestrian-track and video-sequence levels.

> **Research caution:** This notebook investigates associations. Statistical significance does not establish that occlusion causes reconstruction error. Manual labels and geometric overlap measures should be interpreted according to their definitions and limitations.

## Main objectives

- Prepare a balanced sample of pedestrian observations for manual occlusion annotation.
- Generate contact sheets to support visual inspection of pedestrian crops.
- Provide an interactive annotation interface.
- Validate and summarise manual occlusion labels.
- Compare reconstruction error across occlusion categories and sources.
- Examine whether associations remain after accounting for behavioural anomaly scores, bounding-box overlap, data split, and sequence-level differences.
- Perform sensitivity analyses to assess the influence of individual tracks, sequences, and observations.

## Notebook workflow

The notebook is organised as a sequence of experiments. The main stages are:

### 1. Annotation sample preparation

The notebook loads the previously generated experimental data, including:

- `experiment3_disentanglement.csv`
- `experiment5_interperson_overlap.csv`
- `trajectory_features.csv`

It prepares a balanced annotation sample of 120 observations and creates pedestrian-crop contact sheets. The notebook uses Kaggle input paths, so the attached datasets and paths must match the expected locations or be updated.

### 2. Manual annotation

An interactive `ipywidgets` interface displays pedestrian crops and allows the annotator to record occlusion information, including:

- Manual occlusion label
- Occlusion source
- Occlusion severity
- Annotation confidence
- Notes, where applicable

The annotation CSV is saved so that work can be reviewed and continued. The notebook also contains batch-level checks for annotation completeness.

Manual labels should be based on the visible image evidence. Do not change labels to obtain a preferred statistical result.

### 3. Annotation validation and descriptive analysis

The notebook checks annotation completeness and examines the distribution of occlusion labels and sources. It also compares occlusion categories across the visual–behavioural experimental groups.

### 4. Statistical significance testing

The notebook includes non-parametric comparisons, including:

- Kruskal–Wallis tests for comparisons across multiple groups.
- Mann–Whitney U tests for pairwise comparisons.
- Holm correction for multiple pairwise tests.
- Cliff's delta for effect-size estimation.

### 5. Behaviour-adjusted regression

Regression analyses investigate the association between occlusion labels and log reconstruction MSE while accounting for selected covariates. Depending on the experiment, these include:

- Behavioural anomaly score.
- Maximum person-overlap measure.
- Train/test split or sequence fixed effects.
- Cluster-robust standard errors by pedestrian track or video sequence.

The notebook avoids using the visual–behavioural group as a predictor in the relevant adjusted model because the visual grouping is derived from reconstruction error.

### 6. Robustness and sensitivity analyses

Further experiments examine whether the findings are sensitive to:

- Excluding selected observations or data splits.
- Occlusion source categories (person, object, or none).
- Bounding-box overlap adjustment.
- Removing one video sequence at a time.
- Sequence fixed effects.
- Track-level versus sequence-level clustering.
- Wild cluster bootstrap inference.
- High-leverage and influential observations.
- Sequences with insufficient source-category variation.
- Paired within-sequence comparisons.

The later notebook sections also outline paired permutation and bootstrap analyses and a final evidence-synthesis stage. Check that each cell has been completed and executed before treating its outputs as available results.

## Dataset and required inputs

This notebook is an analysis stage and is **not self-contained**. It expects outputs from preceding experiments and the pedestrian crop dataset.

| Input | Purpose |
|---|---|
| `experiment3_disentanglement.csv` | Visual–behavioural observation data |
| `experiment5_interperson_overlap.csv` | Inter-person bounding-box overlap measurements |
| `trajectory_features.csv` | Trajectory information and crop references |
| Pedestrian crop images | Images used for manual inspection and annotation |

The notebook also reads and updates annotation files created during its workflow, including:

- `experiment7_balanced_annotations.csv`
- `experiment8_manual_annotation.csv`

The exact Kaggle input paths are defined in the notebook. Attach the relevant Kaggle notebook outputs/datasets and the pedestrian-crop dataset, then verify the paths before execution. If your Kaggle usernames, dataset names, or input locations differ, update the path variables accordingly.

## Software requirements

The notebook uses:

- Python
- pandas
- NumPy
- Matplotlib
- Pillow
- ipywidgets
- SciPy
- statsmodels
- IPython

Install the packages in a compatible Python environment with:

```bash
pip install pandas numpy matplotlib pillow ipywidgets scipy statsmodels ipython
```

The notebook was prepared for Kaggle Notebooks and uses paths such as `/kaggle/input/` and `/kaggle/working/`. Running it in Google Colab or locally requires adapting those paths and ensuring that the interactive widget interface is supported.

## How to run

1. Open `fork-of-se601-exp2.ipynb` in Kaggle Notebooks.
2. Attach the required outputs from the preceding experiments.
3. Attach the pedestrian-crop image dataset.
4. Inspect the input paths in the notebook and update them if necessary.
5. Run the notebook cells in their intended workflow order.
6. Generate the balanced annotation sample and contact sheets.
7. Complete the manual annotations using the interactive interface.
8. Run the annotation validation cells and resolve missing or inconsistent labels.
9. Execute the descriptive, statistical, regression, and sensitivity analyses.
10. Save the generated CSV files and figures for reporting.

**Important:** The notebook contains cells that continue annotation batches and later analyses. Follow the headings and dependencies in the notebook; do not run a downstream analysis before its required annotation or result file has been created.

## Outputs

The notebook creates or updates files in `/kaggle/working/`. Outputs referenced in the notebook include:

| Output file or folder | Purpose |
|---|---|
| `experiment7_balanced_annotations.csv` | Balanced sample prepared for annotation |
| `experiment7_balanced_sheets/` | Contact sheets and observation manifest |
| `experiment8_manual_annotation.csv` | Manual annotation records |
| `experiment9_occlusion_group_counts.csv` | Occlusion counts by experimental group |
| `experiment9_occlusion_group_percentages.csv` | Occlusion percentages by group |
| `experiment9_occlusion_sources.csv` | Summary by occlusion source |
| `experiment10_pairwise_statistics.csv` | Pairwise statistical comparisons |
| `experiment11_regression_results.csv` | Initial regression results |
| `experiment13_revised_regression.csv` | Revised regression results |
| `experiment23_model_comparison.csv` | Model comparison output |
| `experiment23_non_singleton_data.csv` | Data used for non-singleton sequence analysis |
| `experiment23_within_sequence_data.csv` | Data used for within-sequence analysis |
| `experiment24_paired_sequence_results.csv` | Paired sequence-level results |
| `experiment24_paired_loo_results.csv` | Leave-one-sequence-out results |
| `experiment25_paired_adjusted_data.csv` | Behaviour- and overlap-adjusted paired data |
| `experiment25_paired_adjusted_loo.csv` | Leave-one-sequence-out adjusted results |
| `experiment26_model_comparison.csv` | Additional model comparison |
| `experiment26_loo_results.csv` | Leave-one-sequence-out results |
| `experiment27_statistical_summary.csv` | Statistical summary |
| `experiment27_loo_results.csv` | Leave-one-sequence-out results |

Files are produced only when their corresponding cells execute successfully. The final output set may therefore vary with the cells run and the available input data.

## Reproducibility

For reproducible analysis:

- Use the same versions of the input datasets and preceding experiment outputs.
- Preserve the original train, validation, and test split information.
- Keep observation, track, and sequence identifiers unchanged.
- Preserve the annotation CSV and record any manual label revisions.
- Use the same annotation criteria for all observations.
- Run the analysis cells after the final annotation updates.
- Retain the generated CSV outputs and notebook execution environment details.

## Limitations

- Manual annotation is subject to human judgement and possible annotator disagreement.
- Bounding-box overlap is a geometric proxy and is not equivalent to confirmed visual occlusion.
- The analysis is based on a selected sample; results may not generalise to all video sequences or datasets.
- Observations from the same pedestrian track or video sequence may not be independent. The notebook therefore explores clustered and sequence-aware approaches, but these methods have limitations when the number of clusters is small.
- Small sample sizes can make regression estimates, bootstrap intervals, and statistical tests unstable.
- Exploratory analyses should be distinguished from confirmatory hypotheses and interpreted with appropriate caution.
- Association between an occlusion label and reconstruction error does not demonstrate causality.

## Repository and data policy

This repository is intended to share the notebook and analysis workflow. Do not commit dataset images, restricted benchmark files, private annotations, or large generated outputs unless you have permission and the repository is intended to host them. Follow the applicable UCSD Ped2 and source-dataset terms.

## Citation

If this notebook supports a publication, cite the associated research paper and the original dataset. Add the final bibliographic references here when they are available.
