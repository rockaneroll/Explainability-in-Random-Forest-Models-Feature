# Explainability in Random Forest Models

This project demonstrates using **Explainable AI (XAI)** techniques to interpret a Random Forest model trained on the **Forest Cover dataset**. The goal is to understand global and local feature contributions to forest cover type predictions using **PDP**, **ICE**, and **ALE** plots.

## Features
- **Partial Dependence Plot (PDP)**: Visualizes the global effect of a feature (e.g., elevation) on predictions.
- **ICE Plot**: Shows individual prediction variability, highlighting how predictions change for specific instances.
- **Accumulated Local Effects (ALE)**: Captures local feature interactions and dependencies, providing a more granular view of feature impacts.
- **Permutation Feature Importance**: Identifies the most influential features, such as elevation and distance to hydrology, that drive model predictions.
- **Model Evaluation**: Test accuracy and a per-class classification report.

## Dataset
The **Forest Cover dataset** is loaded from **OpenML** with `sklearn.datasets.fetch_openml` (`covertype`, version 1). It contains environmental and spatial features to classify forest cover types.

## Requirements
- Python 3.x
- Libraries: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `alibi`, `alepython`, `shap`

## Instructions

**1. Clone the repository**

    git clone https://github.com/rockaneroll/Explainability-in-Random-Forest-Models-Feature.git
    cd Explainability-in-Random-Forest-Models-Feature

**2. Install dependencies**

    pip install -r requirements.txt

ALEPython is installed from its GitHub repository.

**3. Run the notebook**

Open `AIPI_Assignment_6.ipynb` on Google Colab or locally to view the results and analysis.

## Results
- **Accuracy**: 0.872 on the test set (22,079 samples).
- The notebook also prints R² (0.488) and MSE (0.953). These are computed on encoded class labels, so accuracy is the figure to read for this classifier.
- Key insights on how features like elevation, aspect, and distance to hydrology influence forest cover predictions.
