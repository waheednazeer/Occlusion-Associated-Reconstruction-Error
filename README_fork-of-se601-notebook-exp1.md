# Investigating Occlusion-Associated Reconstruction Error in Self-Supervised Crowd Anomaly Detection

This repository contains a Kaggle notebook that builds a person-crop
reconstruction baseline for studying reconstruction error in crowd
anomaly detection. The notebook processes pedestrian tracking metadata,
extracts spatiotemporal trajectory features, trains a convolutional
autoencoder (CAE), calculates reconstruction errors, and examines error
patterns across dataset splits, video sequences, and pedestrian tracks.

> **Research focus:** A high reconstruction error is not necessarily
> evidence of abnormal pedestrian behaviour. It may also be associated
> with visual difficulty, including partial occlusion. This notebook
> establishes the visual-reconstruction and trajectory-analysis baseline
> used in the broader research workflow. It does **not** by itself prove
> that occlusion causes reconstruction error or implement a complete
> model that separates occlusion-related and behaviour-related error.

## Contents

-   [Research objective](#research-objective)
-   [Dataset](#dataset)
-   [Notebook workflow](#notebook-workflow)
-   [Model architecture](#model-architecture)
-   [Outputs](#outputs)
-   [Requirements](#requirements)
-   [Running the notebook](#running-the-notebook)
-   [Reproducibility notes](#reproducibility-notes)
-   [Limitations](#limitations)
-   [Research context](#research-context)

## Research objective

The notebook investigates the visual reconstruction behaviour of a
convolutional autoencoder trained on pedestrian crops from the **UCSD
Ped2** dataset. It also extracts movement-related features from tracked
pedestrian trajectories so that visual reconstruction error can later be
examined alongside behavioural characteristics.

The main questions addressed by this notebook are:

1.  Can a convolutional autoencoder learn to reconstruct pedestrian
    image crops?
2.  How are reconstruction errors distributed across training,
    validation, and testing splits?
3.  Do reconstruction errors vary across video sequences and pedestrian
    tracks?
4.  What do original images, reconstructed images, and pixel-level error
    maps reveal about high-error observations?

## Dataset

The notebook uses the Kaggle dataset:

**UCSD Ped2 Person Crop by ID**\
Kaggle dataset slug: `hiunguynththanh/ucsd-ped2-person-crop-by-id`

The expected dataset directory is:

``` text
UCSD_Ped2_Person_Crop_BY_ID/
├── jpg/
│   ├── train/
│   ├── val/
│   └── test/
└── meta/
```

The notebook expects pedestrian crops and tracking metadata, including
per-track JSON files. Image paths and metadata fields are used to
associate each crop with its split, sequence, track, and frame.

The dataset used in the research workflow contains **45,959 person-crop
observations**:

  Split          Observations
  ------------ --------------
  Training             22,825
  Validation            1,944
  Testing              21,190
  **Total**        **45,959**

The dataset includes 28 video sequences and 481 tracked pedestrian
trajectories in the processed metadata. These counts describe the
dataset version used in this project; they may differ if the source
dataset or preprocessing changes.

Please follow the dataset owner's terms and citation requirements when
using the data.

## Notebook workflow

The notebook is organised as a sequence of processing and analysis
stages.

### 1. Dataset inspection and metadata loading

-   Locate pedestrian crop images and metadata JSON files.
-   Inspect the image folder structure and tracking records.
-   Load trajectory observations into a tabular dataset.
-   Check image and metadata availability.

### 2. Spatiotemporal trajectory feature extraction

For each pedestrian track, observations are ordered by frame and grouped
using the split, sequence name, and track ID.

Extracted features include:

-   Bounding-box coordinates (`x1`, `y1`, `x2`, `y2`)
-   Bounding-box centre, width, height, and area
-   Aspect ratio
-   Frame gap and displacement (`dx`, `dy`)
-   Velocity components and speed
-   Acceleration components and acceleration magnitude
-   Movement direction and direction change
-   Track duration and continuity summaries

The extracted trajectory table is saved as `trajectory_features.csv`.

### 3. Image-path and split validation

-   Verify that image paths exist.
-   Inspect JPG and NPY samples where available.
-   Confirm that training, validation, and testing observations are
    separated.
-   Identify the dataset root for efficient image loading.

### 4. Convolutional autoencoder training

The notebook trains a convolutional encoder-decoder using pedestrian
crops resized to 256 × 256 pixels and normalized to the range \[0, 1\].

The model is trained to reconstruct its input image. Training uses the
training split, while the validation split is used for monitoring and
callbacks.

### 5. Reconstruction-error calculation

For each image, the notebook calculates:

-   **Mean Squared Error (MSE):** mean squared pixel difference between
    the original and reconstructed image.
-   **Mean Absolute Error (MAE):** mean absolute pixel difference
    between the original and reconstructed image.

Scores are calculated separately for training, validation, and testing
observations and saved as CSV files.

### 6. Reconstruction-error distribution analysis

The notebook compares reconstruction-error distributions across the
three dataset splits and creates a normalized density histogram.

It also aggregates reconstruction errors by video sequence to examine
whether high errors are broadly distributed or concentrated in
particular sequences.

### 7. Track-level visual-error analysis

Reconstruction scores are grouped by pedestrian track to calculate:

-   Number of observations
-   Mean reconstruction error
-   Median reconstruction error
-   Standard deviation
-   Maximum reconstruction error

A secondary analysis filters tracks with at least 20 observations. This
is an analysis inclusion threshold, not a statement that shorter tracks
are invalid.

### 8. Visual inspection of reconstruction errors

For selected high-error test tracks, the notebook displays:

1.  Original pedestrian crop
2.  Autoencoder reconstruction
3.  Pixel-level absolute error map

This visual inspection can help identify image characteristics that may
be associated with high reconstruction error. It is exploratory and does
not provide ground-truth occlusion labels.

## Model architecture

The notebook uses a convolutional autoencoder implemented with
TensorFlow/Keras.

  Component        Configuration
  ---------------- -----------------------------------------------------------
  Input            256 × 256 × 3 RGB image
  Encoder          4 strided convolution layers: 32, 64, 128, 256 filters
  Bottleneck       Convolution layer with 128 filters
  Decoder          4 transposed convolution layers: 256, 128, 64, 32 filters
  Output           3-channel sigmoid reconstruction
  Optimizer        Adam
  Learning rate    0.001
  Loss             Mean Squared Error
  Metric           Mean Absolute Error
  Batch size       32
  Maximum epochs   30
  Random seed      42

Training callbacks include early stopping, best-validation-loss model
checkpointing, and learning-rate reduction on plateau.

The notebook saves the best checkpoint as `best_autoencoder.keras` and
the final model as `final_autoencoder.keras`.

## Outputs

The notebook writes generated files to `/kaggle/working/` when run on
Kaggle.

  ----------------------------------------------------------------------------------
  Output file                                    Description
  ---------------------------------------------- -----------------------------------
  `trajectory_features.csv`                      Frame-level spatial and behavioural
                                                 trajectory features

  `train_reconstruction_scores.csv`              Training observations with
                                                 reconstruction MSE and MAE

  `val_reconstruction_scores.csv`                Validation observations with
                                                 reconstruction MSE and MAE

  `test_reconstruction_scores.csv`               Testing observations with
                                                 reconstruction MSE and MAE

  `best_autoencoder.keras`                       Model checkpoint with the best
                                                 validation loss

  `final_autoencoder.keras`                      Final saved autoencoder model

  `normalized_reconstruction_distribution.png`   Normalized reconstruction-error
                                                 distributions across splits

  `sequence_visual_analysis.csv`                 Sequence-level reconstruction-error
                                                 statistics

  `sequence_level_error.png`                     Sequence-level mean
                                                 reconstruction-error plot

  `track_visual_errors.csv`                      Track-level reconstruction-error
                                                 statistics

  `reliable_track_visual_errors.csv`             Track-level statistics for tracks
                                                 with at least 20 observations

  `track_reconstruction_error_maps.png`          Original, reconstructed, and
                                                 pixel-error-map comparison
  ----------------------------------------------------------------------------------

Some intermediate inspection cells display results in the notebook
rather than saving a separate output file.

## Requirements

The notebook is designed for Kaggle Notebooks. Main dependencies
include:

-   Python
-   TensorFlow / Keras
-   NumPy
-   pandas
-   Matplotlib
-   Pillow
-   scikit-learn
-   tqdm
-   OpenCV (headless package in the notebook setup)
-   kagglehub

The notebook includes a package-installation cell for several supporting
libraries. TensorFlow is also required for model training and
reconstruction scoring. A Kaggle GPU accelerator is recommended, but
actual runtime depends on the selected hardware and dataset access.

## Running the notebook

1.  Open the notebook in Kaggle or upload it to a compatible Jupyter
    environment.
2.  Add the **UCSD Ped2 Person Crop by ID** dataset to the notebook's
    input data.
3.  Confirm that the dataset directory matches the expected path in the
    notebook. If your Kaggle dataset mount differs, update
    `DATASET_ROOT` and the metadata search paths.
4.  Enable a GPU accelerator if available.
5.  Run the notebook cells in order, starting with dataset inspection
    and metadata loading.
6.  Check that `trajectory_features.csv` is created before running the
    autoencoder section.
7.  Allow the model-training cell to finish before calculating
    reconstruction scores.
8.  Review the generated CSV files, plots, and reconstruction
    visualizations in `/kaggle/working/`.

The notebook uses Kaggle-specific paths such as `/kaggle/input` and
`/kaggle/working`. For local execution, update these paths and ensure
the dataset is downloaded and accessible.

## Reproducibility notes

-   The notebook sets the TensorFlow/Keras random seed to `42`.
-   Training, validation, and test splits are kept separate in the
    processing workflow.
-   The validation split is used for model monitoring and checkpoint
    selection.
-   Reconstruction thresholds are not arbitrarily imposed in this
    notebook; the initial analysis focuses on measuring and comparing
    error distributions.
-   The notebook's trajectory and reconstruction outputs depend on the
    exact dataset version, preprocessing, TensorFlow version, and
    hardware environment.

## Limitations

-   Reconstruction error is a measure of image reconstruction
    difference; it is not, by itself, a verified anomaly label.
-   A high reconstruction error does not establish abnormal behaviour.
-   Bounding-box and trajectory features are behavioural or geometric
    proxies, not ground-truth labels of pedestrian intent or
    abnormality.
-   The visual inspection stage is exploratory. The notebook does not
    create pixel-level ground-truth occlusion masks.
-   This notebook does not implement a complete
    occlusion-versus-behaviour error attribution model.
-   It does not establish that occlusion causes higher reconstruction
    error, nor does it demonstrate improved anomaly-detection accuracy
    or reduced false alarms.
-   Findings from UCSD Ped2 should not automatically be generalized to
    other surveillance datasets or environments.

## Research context

This notebook provides the initial data-processing, trajectory-feature,
and visual-reconstruction baseline for a broader research investigation
into **occlusion-associated reconstruction error in self-supervised
crowd anomaly detection**.

Subsequent research analyses may combine reconstruction scores with
manually reviewed occlusion annotations, behavioural deviation measures,
overlap proxies, and sequence-aware statistical analyses. Those
additional analyses should be documented separately and should not be
assumed to be implemented in this notebook.

## Citation

If you use this notebook or build on this work, cite the associated
research manuscript when it is publicly available. Also cite the
original UCSD Ped2 dataset and the Kaggle person-crop dataset according
to their respective citation instructions.

------------------------------------------------------------------------

**Note:** This README describes the contents of the uploaded notebook
`fork-of-se601-notebook-exp1.ipynb`. It distinguishes the notebook's
implemented baseline workflow from later analyses in the broader
research project.
