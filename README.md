# MRI Segmentation Model Comparison

Comparative evaluation of 2D, 2.5D, and 3D deep-learning architectures
for uterine fibroid segmentation in T2-weighted MRI scans.

## Overview

This project implements and evaluates five segmentation models on paired
MRI volumes and segmentation masks:

-   2D U-Net
-   2D Attention U-Net
-   2.5D U-Net
-   3D U-Net
-   3D SwinUNETR

The pipeline covers dataset discovery and verification, patient-level
data splitting, image preprocessing, local caching, model training,
held-out test evaluation, statistical comparison, and qualitative
visualization.

## Dataset

The experiments use T2-weighted MRI volumes and corresponding NIfTI
segmentation labels.

The notebook's dataset verification found:

-   317 T2 MRI image files.
-   266 segmentation label files.
-   266 matched image-label patient cases.

The matched cases were divided at the patient level:

  Split          Patients   Proportion
  ------------ ---------- ------------
  Training            172        64.7%
  Validation           40        15.0%
  Test                 54        20.3%
  **Total**       **266**     **100%**

Patient-level splitting is used to keep each patient's data within a
single split and avoid patient overlap between training, validation, and
testing.

The preprocessing pipeline resamples the in-plane image spacing to 1.0
mm while preserving native slice spacing. It applies per-volume
foreground z-score normalization and caches preprocessed volumes for
training.

**Dataset access:** The MRI data and segmentation labels are not
included in this repository. They must be obtained from an authorized
source and placed in the directory structure expected by the notebook.
Do not upload identifiable medical images or patient data to a public
repository.

## Models

  Model                Input approach
  -------------------- ----------------------------------------------
  2D U-Net             Individual image slices
  2D Attention U-Net   Individual image slices with attention gates
  2.5D U-Net           Adjacent-slice context
  3D U-Net             Volumetric input
  3D SwinUNETR         3D transformer-based segmentation

The notebook uses PyTorch and MONAI. The 3D SwinUNETR pipeline uses
sliding-window inference for volumetric prediction.

## Evaluation

The models are evaluated on the held-out test set of 54 patients.
Reported metrics include:

-   Dice score
-   95th-percentile Hausdorff distance (HD95)
-   Precision
-   Recall
-   Inference time per volume
-   Peak GPU memory usage

The notebook also performs paired per-patient Wilcoxon signed-rank
tests, using 2D U-Net as the baseline, and generates:

-   A test-set Dice score boxplot.
-   Qualitative comparisons between ground truth and model predictions.

## Reported Test Results

The following values are taken from the final project summary generated
by the notebook.

  ----------------------------------------------------------------------------
  Model          Mean Dice    Dice Std.    HD95 (mm)    Precision       Recall
                                   Dev.                           
  ----------- ------------ ------------ ------------ ------------ ------------
  2D U-Net          0.3392       0.3016     108.2655       0.3099       0.5971

  2D                0.3833       0.3046      93.5138       0.3843       0.5436
  Attention                                                       
  U-Net                                                           

  2.5D U-Net        0.3870       0.3148      70.1607       0.3688       0.5737

  3D U-Net          0.3614       0.3100      83.7999       0.4138       0.4083

  3D                0.1484       0.2123     129.4669       0.2588 Not reported
  SwinUNETR                                                         clearly in
                                                                  the exported
                                                                       summary
  ----------------------------------------------------------------------------

The 2.5D U-Net achieved the highest mean test Dice score in this run
(0.3870). The 2D Attention U-Net achieved a mean Dice score of 0.3833.
These results describe this experiment and should not be interpreted as
a general ranking of the architectures.

## Statistical Comparison

The notebook reports paired Wilcoxon signed-rank tests comparing each
model with the 2D U-Net baseline:

  Comparison                          p-value
  --------------------------------- ---------
  2D Attention U-Net vs. 2D U-Net      0.0020
  2.5D U-Net vs. 2D U-Net              0.0013
  3D U-Net vs. 2D U-Net                0.4997
  3D SwinUNETR vs. 2D U-Net            0.0000

A displayed p-value of `0.0000` is rounded output, not a mathematically
zero probability.

## Hardware and Software

The recorded run used:

-   NVIDIA H100 PCIe GPU
-   Approximately 39.5 GB total GPU memory
-   CUDA 13.0
-   Python 3.12.3
-   PyTorch 2.9.0
-   MONAI 1.6.1

The notebook uses additional scientific Python and medical-imaging
packages, including NumPy, pandas, NiBabel, SciPy, scikit-learn, and
Matplotlib.

Exact package versions and a reproducible environment file should be
maintained alongside the notebook when preparing a reproducible release.

## Repository Contents

The repository is intended to contain the experiment notebook, result
summaries, and selected visualizations, for example:

``` text
MRI-Segmentation-Model-Comparison/
├── README.md
├── notebook/
│   └── fibroid_segmentation.ipynb
├── results/
│   ├── FINAL_PROJECT_RESULTS.xlsx
│   ├── per_patient_test_metrics.xlsx
│   ├── qualitative_comparison.png
│   └── test_dice_boxplot.png
└── models/
    └── (optional model checkpoints)
```

This is a suggested organization. Adjust the paths and filenames to
match the files actually committed to the repository. Raw patient data
and large model checkpoints should not be committed unless their
redistribution is explicitly permitted.

## Running the Notebook

1.  Set up an environment with the required Python, PyTorch, MONAI, and
    medical-imaging dependencies.
2.  Configure the MRI image directory, label directory, and output/cache
    directories in the notebook.
3.  Make the authorized dataset available in the expected directory
    structure.
4.  Run the notebook cells in order to verify the data, create
    patient-level splits, preprocess and cache volumes, train the
    models, and evaluate them.
5.  Review the generated metrics, statistical tests, and visualizations.

The notebook currently contains environment-specific paths. Update these
paths before running it on another machine.

## Data Privacy and Usage

This project concerns medical imaging data. Ensure that dataset access,
processing, and redistribution comply with the source dataset's license,
institutional requirements, and applicable privacy rules. Do not publish
patient-identifiable information, raw scans, or segmentation labels in a
public repository.

## Notes

-   Reported metrics are specific to the run documented in the
    accompanying notebook export.
-   Training and test results depend on the dataset split,
    preprocessing, hardware, and model configuration.
-   A complete reproduction requires the source MRI data and labels,
    dependencies, and any required trained checkpoints.
