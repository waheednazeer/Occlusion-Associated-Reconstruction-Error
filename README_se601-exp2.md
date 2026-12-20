# Visual–Behavioural Disentanglement and Occlusion Analysis

This repository contains a Kaggle notebook for analysing the relationship between visual reconstruction error, pedestrian behaviour, bounding-box overlap, and possible crop truncation in the **UCSD Ped2** video-anomaly-detection dataset.

The notebook combines trajectory features with reconstruction scores, separates observations into four visual–behavioural groups, calculates geometric indicators related to possible occlusion, and prepares samples for manual visual annotation.

> **Important:** Bounding-box overlap and crop-boundary measurements are proxies. They do not, by themselves, prove that a person is visually occluded.

## Repository contents

```text
.
├── README.md
├── se601-exp2.ipynb
└── requirements.txt
```

## Research and experimental workflow

### 1. Merge trajectory features and reconstruction scores

The notebook loads trajectory features and reconstruction-score CSV files from the preceding experiment. Records are matched using:

- `split`
- `seq_name`
- `track_id`
- `frame_idx`

Duplicate keys are removed and the merge is validated as one-to-one.

### 2. Visual–behavioural disentanglement

The notebook calculates a behavioural anomaly score from three trajectory features:

- Speed
- Acceleration
- Direction change

Robust standardisation uses training-set statistics (median and median absolute deviation). The visual and behavioural thresholds are derived from the 95th percentile of the corresponding training observations.

Each observation is assigned to one of four groups:

| Group | Visual reconstruction error | Behavioural anomaly score |
|---|---|---|
| High Visual + High Behaviour | High | High |
| High Visual + Low Behaviour | High | Low |
| Low Visual + High Behaviour | Low | High |
| Low Visual + Low Behaviour | Low | Low |

### 3. Bounding-box and crop-boundary analysis

Bounding-box coordinates are inspected to calculate geometric indicators such as proximity to the frame boundary, boundary contact, crop truncation, and crop coverage. These measurements are used to flag potentially truncated observations; they are not ground-truth occlusion labels.

The notebook assumes UCSD Ped2 frame dimensions of **360 × 240 pixels** in its boundary analysis.

### 4. Inter-person overlap analysis

Bounding boxes belonging to different people in the same frame are compared. The notebook calculates overlap-related measures, including maximum overlap and the number of overlapping people, and summarises the results across experimental groups.

Overlap is interpreted as a possible occlusion indicator, not definitive evidence of visual obstruction.

### 5. Visual inspection

Selected test observations are linked to their pedestrian crop images. Contact sheets are generated to support visual comparison of observations with different visual, behavioural, and overlap characteristics.

### 6. Manual annotation preparation

The notebook creates a CSV file containing selected observations (up to 30 per experimental group) and blank fields for human review:

- `visual_occlusion`
- `occlusion_severity`
- `subject_visibility`
- `image_quality_issue`
- `annotator_notes`

Four contact sheets are generated, one for each visual–behavioural group. An observation manifest maps image identifiers to their corresponding records.

## Dataset and input files

The notebook expects the following files from the preceding experiment:

| Input | Purpose |
|---|---|
| `trajectory_features.csv` | Trajectory measurements, bounding boxes, and crop paths |
| `train_reconstruction_scores.csv` | Training reconstruction metrics |
| `val_reconstruction_scores.csv` | Validation reconstruction metrics |
| `test_reconstruction_scores.csv` | Test reconstruction metrics |
| UCSD Ped2 Person Crop by ID images | Pedestrian crops used for visual inspection |

The CSV files must contain the columns required by the notebook. In particular, the merge uses `split`, `seq_name`, `track_id`, and `frame_idx`; trajectory data includes `raw_bbox_xyxy`, `speed`, `acceleration`, and `direction_change`; reconstruction scores include `reconstruction_mse`.

The notebook currently uses Kaggle input paths referring to the preceding notebook and the **UCSD Ped2 Person Crop by ID** dataset. If your Kaggle dataset or notebook paths differ, update the corresponding path variables before running it.

Do not assume that attaching only the notebook is sufficient: the required CSV files and crop images must also be available in the Kaggle environment.

## Requirements

The notebook uses Python and the following packages:

- pandas
- NumPy
- Matplotlib
- Pillow
- Python standard-library modules including `os`, `glob`, and `ast`

Install the Python dependencies with:

```bash
pip install -r requirements.txt
```

## Running the notebook

1. Upload `se601-exp2.ipynb` to your GitHub repository.
2. Open the notebook in Kaggle.
3. Attach the required CSV files produced by the preceding experiment.
4. Attach the UCSD Ped2 Person Crop by ID dataset.
5. Check and, if necessary, update the Kaggle input paths in the notebook.
6. Run the notebook cells in order.
7. Review the generated CSV summaries and contact sheets.
8. Complete the manual annotation fields when conducting visual verification.

**Execution environment:** Kaggle Notebooks. The notebook uses Kaggle-specific paths such as `/kaggle/input/` and `/kaggle/working/`; these paths must be adapted when running outside Kaggle.

## Generated outputs

The notebook writes its generated files to `/kaggle/working/`. These include:

| Output | Description |
|---|---|
| `experiment2_combined.csv` | Initial merge of test reconstruction scores and trajectory features |
| `experiment2_all_splits.csv` | Merged training, validation, and test records |
| `experiment3_disentanglement.csv` | Observation-level visual–behavioural scores and group labels |
| `experiment3_group_summary.csv` | Summary statistics by split and experimental group |
| `experiment4_occlusion_proxies.csv` | Bounding-box and crop-boundary indicators |
| `experiment4_occlusion_summary.csv` | Summary of the geometric occlusion proxies |
| `experiment5_interperson_overlap.csv` | Inter-person bounding-box overlap measurements |
| `experiment5_overlap_summary.csv` | Group-wise overlap summary |
| `experiment7_manual_annotations.csv` | Selected observations with fields for manual annotation |
| `experiment7_contact_sheets/` | Contact-sheet images and `observation_manifest.csv` |

The exact files produced depend on successful execution of the relevant notebook cells and availability of the expected input data.

## Reproducibility notes

For repeatable experiments:

- Use the same UCSD Ped2 data and pedestrian-crop dataset versions.
- Use the same trajectory-feature and reconstruction-score files.
- Preserve the training, validation, and test split labels.
- Derive the behavioural and visual thresholds from training observations as implemented in the notebook.
- Keep the observation key columns consistent across input CSV files.
- Preserve the generated observation manifest when completing manual annotations.

## Limitations

- Bounding-box overlap does not necessarily mean that one pedestrian obscures another.
- A bounding box near a frame edge may indicate truncation, but does not establish occlusion.
- The notebook prepares data and analysis for visual verification; it does not independently create ground-truth occlusion labels.
- Manual inspection and annotation are required to verify whether an observation contains visible occlusion.
- The notebook does not, by itself, establish the detection accuracy or real-time performance of a complete video anomaly detection system.

## License and data usage

Add a repository license only after confirming that you have the right to license the notebook and associated materials. Follow the UCSD Ped2 dataset and pedestrian-crop dataset terms when downloading, using, or redistributing those data. Do not upload third-party datasets to this repository unless their terms permit redistribution.

## Citation

If you use this notebook in academic work, cite the associated research paper or project when available. Add the complete bibliographic reference here once it has been finalised.
