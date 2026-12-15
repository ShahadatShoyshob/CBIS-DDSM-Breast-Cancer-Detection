# CBIS-DDSM Breast Cancer Detection

A final-year university project that applies image preprocessing, mammography segmentation, deep learning, and explainable AI to the CBIS-DDSM breast cancer dataset.

The project compares transfer-learning CNN models and a hybrid CNN-transformer model for identifying malignant mammogram findings. It also includes Grad-CAM and LIME explanations, probability calibration, and model evaluation.

[Open the Jupyter Notebook](./CBIS-DDSM%20Breast%20Cancer%20Detection.ipynb)

[View the Final Report](./Final%20report.pdf)

[View the Updated Report](./CBIS_DDSM_Updated_Report.pdf)

## Project Overview

The CBIS-DDSM (Curated Breast Imaging Subset of the Digital Database for Screening Mammography) dataset contains mammogram images, ROI masks, abnormality metadata, and pathology labels. This project:

- Downloads and prepares the calcification and mass subsets.
- Normalizes pathology labels and builds image, mask, and metadata paths.
- Preprocesses images and extracts mammography regions of interest.
- Trains segmentation and binary classification models.
- Compares ResNet50, ResNet152, VGG16, and a hybrid CNN-transformer model.
- Evaluates performance using accuracy, precision, sensitivity, specificity, F1 score, ROC-AUC, PR-AUC, MCC, and Brier score.
- Uses Grad-CAM and LIME to inspect model predictions.
- Applies temperature scaling to improve probability calibration.

## Dataset

Dataset: [CBIS-DDSM Breast Cancer Image Dataset on Kaggle](https://www.kaggle.com/datasets/awsaf49/cbis-ddsm-breast-cancer-image-dataset)

The notebook downloads the dataset with `kagglehub` and uses the JPEG mammogram images together with associated ROI masks and CSV metadata. The prepared project data contains 3,567 cases in the notebook's combined calcification and mass dataset.

The pathology labels used in the project are:

- `BENIGN`
- `BENIGN_WITHOUT_CALLBACK`
- `MALIGNANT`

Malignant cases are treated as the positive class during binary classification.

## Models

### Mammography Segmentation

The preprocessing pipeline creates processed 224 x 224 images and corresponding masks. It also supports cropping around the abnormality with configurable margins.

### Transfer-Learning CNNs

The notebook evaluates the following ImageNet-pretrained backbones:

- ResNet50
- ResNet152
- VGG16

The backbone is initially frozen while a classification head is trained. Fine-tuning is then supported for selected backbone layers.

### Hybrid CNN-Transformer

A CNN backbone is combined with transformer-style sequence and attention layers to model both local image features and broader spatial relationships.

## Model Results

The following results are reported in the notebook:

| Model | Accuracy | Sensitivity | Specificity | ROC-AUC | PR-AUC | F1 | MCC |
|---|---:|---:|---:|---:|---:|---:|---:|
| ResNet50 | 72% | 73% | 71% | — | — | 70% | 0.43 |
| Hybrid CNN-Transformer | 69% | 81% | 60% | 80% | 74% | — | — |
| VGG16 | 68% | 64% | 71% | — | — | — | 0.35 |
| ResNet152 | — | 69% | — | 77% | 71% | — | — |

The hybrid model has the strongest sensitivity and ranking performance, making it particularly useful when reducing missed malignant findings is important. ResNet50 provides a more balanced result, while VGG16 has lower overall sensitivity. ResNet152 provides stable general-purpose performance.

> These figures summarize the notebook's reported experimental results. They should not be interpreted as a guarantee of clinical performance.

## Explainable AI

The project includes:

- **Grad-CAM:** Highlights image regions that contribute most strongly to a CNN prediction.
- **LIME:** Estimates which image regions affect the local prediction by perturbing the input.
- **Temperature scaling:** Calibrates model probabilities and is evaluated with calibration curves and five-fold stability checks.

## Requirements

The notebook was developed for Google Colab. The main dependencies are:

- Python 3
- TensorFlow and Keras
- NumPy
- Pandas
- OpenCV
- scikit-learn
- Matplotlib
- Seaborn
- Pillow
- SciPy
- Tabulate
- tqdm
- kagglehub
- Lime

## Running the Project

### Google Colab

1. Open `CBIS-DDSM Breast Cancer Detection.ipynb` in Google Colab.
2. Enable a GPU runtime under **Runtime > Change runtime type**.
3. Mount Google Drive if you want processed images and trained models to be saved outside the session.
4. Update the notebook's `BASE_PATH` and `DRIVE_PATH` variables if necessary.
5. Run the cells in order.
6. Use the Kaggle dataset download cell to obtain the CBIS-DDSM data.

The notebook expects data and generated artifacts to be stored in Google Drive by default. The configured project path is:

```text
/content/drive/MyDrive/CBIS-DDSM: Breast Cancer Image Dataset
```

### Local Jupyter

```bash
python -m venv .venv
source .venv/bin/activate
pip install jupyter kagglehub tensorflow numpy pandas matplotlib seaborn pillow opencv-python scikit-learn scipy tabulate tqdm lime
jupyter notebook
```

Open the notebook and update the dataset and Google Drive paths for your local environment. A GPU-enabled TensorFlow installation is recommended for model training.

## Repository Structure

```text
.
├── CBIS-DDSM Breast Cancer Detection.ipynb
├── CBIS_DDSM_Updated_Report.pdf
├── Final report.pdf
└── README.md
```

## Limitations

- Retrospective dataset performance may not generalize to different hospitals or imaging devices.
- The notebook uses a fixed train/test split and project-specific preprocessing choices.
- Explainability outputs support investigation but do not prove a clinical cause.
- This project is a research and educational prototype, not a diagnostic system.

## Medical Disclaimer

This repository is for academic and research purposes only. It must not be used as a substitute for professional medical advice, diagnosis, or treatment.

## Author

**Shahadat Shoyshob**

[GitHub Profile](https://github.com/ShahadatShoyshob)
