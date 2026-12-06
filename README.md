
# SurfaceIQ 🔍
### Intelligent Steel Surface Defect Detection & Classification

SurfaceIQ is a Machine Learning and Computer Vision project focused on identifying and classifying steel surface defects using image processing, handcrafted feature extraction, and deep learning-based feature representations.

The project explores multiple classification approaches, performs hyperparameter tuning, evaluates model generalization, and applies explainability techniques to understand model predictions.

---

## 🌟 Key Features

- Steel surface defect classification across six categories.
- Image quality assessment and duplicate detection.
- Image preprocessing and dataset preparation.
- Handcrafted feature extraction using GLCM, HOG, and LBP.
- Deep learning feature extraction using MobileNetV3-Small and ResNet18.
- Development and comparison of seven classification models.
- Hyperparameter tuning using stratified cross-validation.
- Model evaluation using independent test data.
- Explainability using permutation feature importance and image occlusion.

---

## 🗂️ Project Structure

```text
SurfaceIQ/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   ├── 03_data_preparation.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_model_development.ipynb
│   ├── 06_model_evaluation.ipynb
│   └── 07_model_explainability.ipynb
│
├── models/
│
├── artifacts/
│   ├── evaluation/
│   └── explainability/
│
├── reports/
│   └── figures/
│
├── .gitignore
├── README.md
├── requirements.txt
└── LICENSE
```

---

## 🏗️ Project Architecture

```text
             NEU Surface Defect Dataset
                         |
                         v
                 Data Understanding
                         |
                         v
               Exploratory Data Analysis
                         |
                         v
                  Data Preparation
                         |
                         v
                 Feature Engineering
                         |
              +----------+----------+
              |                     |
              v                     v
       Handcrafted Features   Deep Learning Features
        GLCM, HOG, LBP       MobileNetV3, ResNet18
              |                     |
              +----------+----------+
                         |
                         v
                 Model Development
                         |
                         v
              Hyperparameter Tuning
                         |
                         v
                 Model Evaluation
                         |
                         v
                Model Explainability
                         |
                         v
                  Final Predictions
```

---

## 📊 Dataset Overview

**Dataset:** NEU Surface Defect Database

The original dataset contains 1,800 grayscale steel surface images distributed equally across six defect categories.

| Defect Category | Original Images |
|---|---:|
| Crazing | 300 |
| Inclusion | 300 |
| Patches | 300 |
| Pitted Surface | 300 |
| Rolled-in Scale | 300 |
| Scratches | 300 |
| **Total** | **1,800** |

### Final Dataset Distribution

After duplicate removal, the modeling dataset contains 1,799 unique images.

| Dataset Split | Images |
|---|---:|
| Training | 1,151 |
| Validation | 288 |
| Testing | 360 |
| **Total** | **1,799** |

The dataset is divided into six defect classes, with no duplicate overlap between the final training, validation, and test splits.

---

## ⚙️ Feature Engineering

The project explores two major feature extraction approaches.

### Handcrafted Feature Extraction

| Technique | Extracted Information |
|---|---|
| GLCM | Texture and spatial relationships |
| HOG | Gradient orientations and structural patterns |
| LBP | Local texture patterns |

### Deep Learning Feature Extraction

| Model | Embedding Dimensions |
|---|---:|
| MobileNetV3-Small | 576 |
| ResNet18 | 512 |

Pretrained deep learning models are used as feature extractors, with the resulting embeddings supplied to traditional machine learning classifiers.

---

## 🤖 Model Development

Seven classification models were developed and evaluated.

| Model | Validation Accuracy | Validation Macro F1 |
|---|---:|---:|
| Dummy Classifier | 16.67% | 0.0476 |
| GLCM + SVM | 88.54% | 0.8860 |
| HOG + SVM | 87.15% | 0.8696 |
| LBP + SVM | 82.99% | 0.8252 |
| MobileNetV3-Small Embeddings + SVM | **98.96%** | **0.9896** |
| Custom CNN | 90.62% | 0.9075 |
| ResNet18 Embeddings + SVM | 98.61% | 0.9861 |

Hyperparameter tuning was performed on the leading deep learning feature-based approaches using stratified cross-validation.

---

## 🏆 Final Model & Evaluation

**Selected Model:** MobileNetV3-Small Embeddings + SVM

The final classifier uses a StandardScaler followed by an RBF-kernel Support Vector Machine.

### Independent Test Performance

| Evaluation Metric | Test Result |
|---|---:|
| Accuracy | **96.67%** |
| Macro Precision | 97.14% |
| Macro Recall | 96.67% |
| Macro F1-Score | **96.61%** |
| Weighted F1-Score | 96.61% |

### Class-wise Performance

| Defect Category | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Crazing | 1.0000 | 1.0000 | 1.0000 |
| Inclusion | 1.0000 | 0.8000 | 0.8889 |
| Patches | 1.0000 | 1.0000 | 1.0000 |
| Pitted Surface | 0.9836 | 1.0000 | 0.9917 |
| Rolled-in Scale | 1.0000 | 1.0000 | 1.0000 |
| Scratches | 0.8451 | 1.0000 | 0.9160 |

The final model correctly classified 348 out of 360 test images.

---

## 🔎 Model Explainability

Explainability techniques were applied to investigate the behavior of the selected model.

- **Permutation Feature Importance:** Evaluated the contribution of extracted embedding features to validation performance.
- **Image Occlusion Analysis:** Examined how masking image regions affected the SVM decision score for a correctly classified validation image.

These analyses provide additional insight into feature behavior and prediction sensitivity.

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Analysis | NumPy, Pandas |
| Visualization | Matplotlib, Seaborn |
| Image Processing | OpenCV, Pillow, scikit-image |
| Machine Learning | Scikit-learn |
| Deep Learning | PyTorch, Torchvision |
| Experiment Tracking | MLflow |
| Development Environment | Jupyter Notebook, VS Code |
| Version Control | Git, GitHub |

---

## 🚀 Installation & Usage

### Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd SurfaceIQ
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Environment

**Windows:**

```bash
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Project

Open the notebooks in Jupyter Notebook or VS Code and execute them in the following order:

1. `01_data_understanding.ipynb`
2. `02_exploratory_data_analysis.ipynb`
3. `03_data_preparation.ipynb`
4. `04_feature_engineering.ipynb`
5. `05_model_development.ipynb`
6. `06_model_evaluation.ipynb`
7. `07_model_explainability.ipynb`

Ensure the dataset is placed in the expected `data/raw/` directory before running the notebooks.

---

## 📌 Project Highlights

- Evaluated seven classification approaches across handcrafted and deep learning feature representations.
- Achieved **96.67% test accuracy** using MobileNetV3-Small embeddings with SVM.
- Obtained a **96.61% test macro F1-score** across six defect categories.
- Performed independent test evaluation and class-wise error analysis.
- Applied model explainability techniques to investigate feature importance and image-region sensitivity.

---

## 👨‍💻 Author

**[Your Name]**

- GitHub: [@tejas-jadhav](https://github.com/TejasMJ)
- LinkedIn: [Tejas Jadhav](https://www.linkedin.com/in/tejas-m-jadhav/)
