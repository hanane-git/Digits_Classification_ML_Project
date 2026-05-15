# ✋ Handwritten Digits Classification using Machine Learning

## 📌 Overview
This project focuses on classifying handwritten digits (0–9) using machine learning algorithms. The goal is to build a complete ML pipeline including preprocessing, dimensionality reduction, model training, evaluation, and comparison of different classifiers.

---

## 📊 Dataset
The dataset used is the **Digits dataset from Scikit-learn**.

- Source: sklearn.datasets.load_digits()
- Number of samples: 1797 images
- Image size: 8x8 pixels
- Classes: 10 (digits from 0 to 9)

Each image is represented as a flattened array of pixel values.

---

## ⚙️ Workflow

The project follows a complete Machine Learning pipeline:

1. Load dataset
2. Visualize sample images
3. Train/Test split
4. Feature scaling (MinMaxScaler)
5. Dimensionality reduction using PCA
6. Model training
7. Prediction
8. Evaluation
9. Model comparison

---

## 📉 Dimensionality Reduction

Principal Component Analysis (PCA) was applied to reduce the feature space from high-dimensional pixel data to a smaller set of components while preserving most of the variance.

- Technique: PCA
- Reduced components: 32

---

## 🤖 Machine Learning Models

The following classification algorithms were used:

- Random Forest Classifier
- Support Vector Machine (SVM)
- K-Nearest Neighbors (KNN)
- Artificial Neural Network (MLPClassifier)

---

## 📏 Evaluation Metrics

Models were evaluated using:

- Accuracy
- Precision (weighted average)
- Recall (weighted average)

Metrics were computed on both training and test sets to evaluate performance and detect overfitting.

---

## 📊 Results Visualization

Bar charts were used to compare model performance based on:

- Training Accuracy
- Testing Accuracy
- Precision
- Recall

This allows a clear visual comparison of all models.

---

## 🧠 Key Insights

- PCA significantly reduced dimensionality while preserving performance.
- SVM and Random Forest performed strongly on this dataset.
- KNN showed competitive results but is sensitive to data scaling.
- Neural Network (MLP) performed well with enough iterations.
- Model comparison is essential for selecting the best classifier.

---

## 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

---

## 🚀 Future Improvements

- Apply Cross Validation for more robust evaluation
- Hyperparameter tuning (GridSearchCV / RandomSearch)
- Add Confusion Matrix and F1-score
- Try advanced models like XGBoost or CNN (Deep Learning)
- Optimize PCA component selection

---

## 👨‍💻 Author

This project was built as part of a Machine Learning learning journey and portfolio development.

---

## 📌 Note

This project demonstrates an end-to-end machine learning workflow including preprocessing, dimensionality reduction, model training, evaluation, and comparison of multiple classifiers.
