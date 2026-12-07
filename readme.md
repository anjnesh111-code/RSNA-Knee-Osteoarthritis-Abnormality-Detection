# RSNA Knee Osteoarthritis & Abnormality Detection

A deep learning and machine learning approach for detecting and classifying knee abnormalities from medical imaging using the RSNA Knee Abnormality Detection dataset.

## Overview

This project explores automated knee abnormality detection using MRI imaging data from the RSNA competition hosted on Kaggle.

The objective is to develop a machine learning pipeline that extracts meaningful imaging representations and predicts multiple knee-related abnormalities, including ligament injuries, meniscal abnormalities, osteoarthritis and other structural conditions.

The project combines deep learning-based feature extraction with classical machine learning to investigate an efficient multi-target classification approach.

## Dataset

- **Source:** RSNA Knee Abnormality Detection – Kaggle Competition
- **Data format:** DICOM medical imaging files
- **Training studies:** Approximately 4,407
- **Fully gold-labelled studies:** 58
- **Prediction targets:** 12 abnormality categories

### Prediction Targets

1. ACL
2. MCL
3. Medial meniscus
4. Lateral meniscus
5. Medial compartment osteoarthritis
6. Lateral compartment osteoarthritis
7. Patellofemoral osteoarthritis
8. Joint effusion
9. Synovitis
10. Baker's cyst
11. Bone contusion
12. Fracture

Dataset access: [RSNA Knee Abnormality Detection – Kaggle](https://www.kaggle.com/competitions/rsna-knee-abnormality-detection)

Note: The original imaging data is not included in this repository. Users must obtain access through Kaggle and comply with the competition's data-use requirements.

## Methodology

The implemented pipeline combines convolutional neural network feature extraction with traditional machine learning.

### 1. Data Processing
- Loading and organizing DICOM imaging studies.
- Processing available imaging series.
- Preparing study-level representations.

### 2. Deep Learning Feature Extraction
- ResNet-50 used as the feature extraction backbone.
- Extracting image-level feature embeddings.
- Aggregating embeddings using mean and standard deviation statistics.

### 3. Feature Engineering
- StandardScaler for feature normalization.
- Principal Component Analysis (PCA) for dimensionality reduction.
- Retaining 16 principal components.

### 4. Classification
- Individual Logistic Regression classifiers for each prediction target.
- Multi-target prediction through independent binary classification models.

## Model Pipeline

```text
Knee MRI DICOM Images
         |
         v
   Image Processing
         |
         v
    ResNet-50
  Feature Extraction
         |
         v
 Mean / Std Aggregation
         |
         v
    StandardScaler
         |
         v
       PCA
   (16 Components)
         |
         v
 Logistic Regression
  (12 Classifiers)
         |
         v
 Abnormality Predictions
```

## Results

The implemented approach achieved the following competition result:

| Metric | Result |
|---|---:|
| Public leaderboard score | 0.651 |
| Approximate leaderboard rank | 5,412 |

These are competition results, not clinical performance measurements or evidence of diagnostic validity.

## Technologies Used

- Python
- PyTorch
- Torchvision
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Pydicom
- Jupyter Notebook

## Repository Structure

```text
RSNA-Knee-Osteoarthritis/
│
├── notebooks/
│   └── rsna-knee-analysis.ipynb
│
├── results/
│   └── figures/
│
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

## Reproducibility

1. Clone this repository.
2. Download the competition dataset from Kaggle.
3. Configure the dataset paths in the notebook.
4. Install the required Python dependencies.
5. Run the notebook in a Kaggle or compatible GPU environment.

## Limitations

- Limited availability of fully gold-labelled studies.
- Computational requirements associated with MRI processing.
- Potential variation across imaging sequences and acquisition protocols.
- Competition leaderboard performance does not establish clinical generalizability.

## Disclaimer

This project is intended for academic and research purposes only. It is not a clinically validated diagnostic system and should not be used for medical decision-making.

## Author

**Anjnesh Singh Tomar**

B.Tech – Artificial Intelligence and Data Science

GitHub: [anjnesh111-code](https://github.com/anjnesh111-code)

LinkedIn: [Anjnesh Singh Tomar](https://www.linkedin.com/in/anjnesh-singh-tomar-05a4b3297/)
