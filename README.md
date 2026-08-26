# Multimodal Cancer Stage Classification

A multimodal deep learning system that combines **medical imaging and clinical data** to classify cancer stage.

## Overview

This project explores whether combining different types of patient data can improve cancer-stage classification.

The system uses:

* **Medical imaging data** to learn representations from tumor voxels.
* **Clinical data** to capture patient-level clinical information.
* **Multimodal fusion** to combine representations from both modalities.

The combined representation is then used to classify the cancer stage.

## Approach

```text
Medical Imaging
      ↓
 Image Encoder
      ↓
Image Embeddings ─────┐
                      │
                      ↓
               Multimodal Fusion
                      ↑
                      │
Clinical Data         │
      ↓               │
Clinical Encoder      │
      ↓               │
Clinical Embeddings ──┘
                      ↓
                 Classifier
                      ↓
                Cancer Stage
```

### Pipeline

1. **Preprocessing**
   Medical imaging and clinical data are prepared for model training. Intermediate layers are dropped to make training data lightweight. Correct patient to sample mappping is done. Data is seperate with proper control so that no training data leaks into testing set.

2. **Feature Representation**
   Deep learning models learn meaningful representations from the imaging (3D mri scans) and clinical modalities.

3. **Embedding Generation**
   The learned representations are converted into feature embeddings.

4. **Multimodal Fusion**
   Image and clinical embeddings are combined into a unified representation.

5. **Classification**
   The fused representation is used to predict the cancer stage.

6. **Evaluation**
   Model performance is evaluated using classification metrics and visualizations.

## Results

The multimodal model achieved **87.25% classification accuracy** on the evaluation dataset.

The project also compares individual modalities against the combined multimodal approach to evaluate the benefit of multimodal learning.

### Model Comparison

![Model Comparison](results/model_comparision.png)

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

> The result images above are generated from the experiments in the accompanying notebook.

## Technologies

* Python
* Tensorflow
* NumPy
* Pandas
* Scikit-learn
* Matplotlib
* Google Colab

## Run the Project

The project is designed to run in **Google Colab**.

### 1. Open the notebook

[Open in Google Colab](https://colab.research.google.com/drive/1k6r_-pni-cfiqTDoeBUj2VDdkPz3X5dH?usp=sharing)

### 2. Run the notebook

In Google Colab, select:

**Runtime → Run all**

The notebook will execute the preprocessing, model training, evaluation, and result generation pipeline.

## Dataset

This project uses data from the **TCGA-BRCA (The Cancer Genome Atlas Breast Invasive Carcinoma)** project.

The imaging data was obtained through the **NCI Imaging Data Commons**, with corresponding clinical information from the TCGA-BRCA project.

The complete dataset is not included in this repository due to its large size. The TCGA-BRCA imaging collection alone exceeds **1 TB**.

**Data sources:**

* [TCGA-BRCA — NCI Imaging Data Commons](https://portal.imaging.datacommons.cancer.gov/collections/tcga_brca/)
* [TCGA-BRCA — NCI Genomic Data Commons](https://gdc.cancer.gov/about-data/publications/brca_2012)
