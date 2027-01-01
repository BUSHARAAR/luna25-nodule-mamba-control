# TriPA-Net: a lightweight tri-plane attention network for lung nodule malignancy prediction in low-dose CT

Code for the manuscript "TriPA-Net: A Lightweight Tri-Plane Attention Network for Lung Nodule Malignancy Prediction in Low-Dose CT with a Controlled Evaluation of Mamba Blocks" (Bushara A. R. and Rahul Krishnan, in preparation).

Research code only. It is not a medical device and must not be used for clinical decisions.

## Main results (locked test: 1161 nodules, 109 malignant)

| Model | Parameters | AUROC [95% CI] |
|---|---|---|
| Main model (ResNet18 stem, token and plane attention) | 0.69 M | 0.900 [0.866, 0.929] |
| Edge model (MobileNetV2 stem, same attention) | 0.07 M | 0.899 [0.868, 0.926] |
| ResNet18 | 11.2 M | 0.883 [0.850, 0.913] |
| Nodule diameter alone | - | 0.823 [0.774, 0.869] |
| Nodule volume alone (added after the locked test) | - | 0.800 [0.749, 0.849] |

- The lead over ResNet18 in AUROC is not statistically significant (Holm-corrected p = 0.16).
- Adding a Mamba block lowered AUROC in all 15 comparisons with a matched control, significantly in 14.
- On LIDC-IDRI, where the label is a radiologist rating, diameter alone (0.904) beat every network.

## Notebooks

The notebooks were run on Kaggle in this order. Each one reads the outputs of earlier notebooks from `/kaggle/input`; its first cell lists the inputs and settings it needs.

| Notebook | Content | GPU |
|---|---|---|
| 01_luna25_data_prep | Download, nodule crops, patient-level split | no |
| 02_cv_baseline_proposed | ResNet18 and stem + bidirectional Mamba, 5 folds | yes |
| 03_cv_backbones | CNN, Transformer, Mamba and hybrid networks, 5 folds | yes |
| 04_lite_ablation_stats | Ablation of the lite CNN, 3 seeds, paired tests | yes |
| 05_mamba_attention | Attention models and matched Mamba versions, 3 seeds | yes |
| 06_explain_int8 | Attention and Grad-CAM test, calibration, int8 conversion | no |
| 07_lidc_data_prep | LIDC-IDRI external test set | no |
| 08_lidc_external | External test on LIDC-IDRI | no |
| 09_size_baseline | Comparison with nodule diameter | no |
| 10_locked_test | Locked test, opened once | no |
| 11_volume_baseline | Comparison with nodule volume (added after the locked test) | no |
| 12_figure_data | Collects the data for the tables and figures | no |

`results/` holds the result tables (CSV) that the notebooks wrote, by notebook number.

The standard Kaggle Python image was used, with `onnx`, `onnxruntime` and `SimpleITK` installed inside the notebooks that need them.

## Data

No images, labels, masks or trained weights are stored here. Get the data from the original sources and follow their licenses:

- LUNA25 images: https://doi.org/10.5281/zenodo.14223624 (CC BY 4.0)
- LUNA25 annotations: https://doi.org/10.5281/zenodo.14673658 (CC BY-NC 4.0, non-commercial)
- LUNA25 nodule masks: Hugging Face data set `wanglab/LUNA25-MedSAM2` (CC BY-NC 4.0)
- LIDC-IDRI scans as in LUNA16: https://doi.org/10.5281/zenodo.3723295 and https://doi.org/10.5281/zenodo.4121926 (CC BY 4.0)
- LIDC-IDRI outlines and ratings: `pylidc`

## Contact

Bushara A. R., Lincoln University College, Malaysia, and KMEA Engineering College, Kerala, India
