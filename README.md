
---

## 5. `machine-learning-mini-projects`

```markdown
# Machine Learning Mini Projects

A collection of end-to-end ML projects covering regression, classification,
deep learning, and computer vision — built with Scikit-learn, TensorFlow, and PyTorch.

## Projects

### 🚲 Bike Rental Demand Prediction
Predicts daily bike rental counts based on weather, season, and time features.
Explores feature engineering, regression models (Linear Regression, Random Forest),
and hyperparameter tuning.
- **Tech:** Scikit-learn, Pandas, Matplotlib

### 🏦 Loan Approval Predictor
Binary classification model that predicts whether a loan application will be approved
based on applicant financial data. Covers data cleaning, class imbalance handling, and model comparison.
- **Tech:** Scikit-learn (Logistic Regression, SVM, Random Forest), Pandas

### 🎬 Movie Genre Classifier
Multi-label text classification that predicts movie genres from plot descriptions.
Uses TF-IDF vectorization and multi-label classification techniques.
- **Tech:** Scikit-learn, NLTK, Pandas

### 🖼️ Tiny ImageNet CNN
Image classification on a subset of ImageNet using a custom CNN architecture.
Explores batch normalization, dropout, and learning rate scheduling.
- **Tech:** TensorFlow/Keras, NumPy

### 👗 Fashion MNIST Classifier
CNN trained on the Fashion-MNIST dataset to classify clothing items into 10 categories.
- **Tech:** TensorFlow/Keras

### 📒 Notebooks
- `11.Training_Deep_Neural_Networks.ipynb` — Deep dive into training techniques: gradient clipping, batch norm, optimizers
- `14.CNNs.ipynb` — CNN fundamentals with visualizations
- `ML_terrain_classification.ipynb` — Terrain type classification from IMU sensor data using 1D CNN vs SVM

## Setup

```bash
git clone https://github.com/satwik-bankapur/machine-learning-mini-projects.git
cd machine-learning-mini-projects

pip install scikit-learn pandas numpy matplotlib seaborn tensorflow jupyter

# Open any notebook
jupyter notebook



Skills Demonstrated
Supervised learning (regression + classification)
Deep learning (CNNs, batch norm, dropout)
Feature engineering and data preprocessing
Model evaluation (confusion matrices, classification reports)
Handling imbalanced datasets

