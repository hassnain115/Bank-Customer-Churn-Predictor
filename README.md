# Bank-Customer-Churn-Predictor
An Artificial Neural Network (ANN) built with Keras &amp; TensorFlow to predict bank customer churn with 98.7% accuracy.

# 🏦 Bank Customer Churn Predictor (ANN)

A Machine Learning project using an **Artificial Neural Network (ANN)** built with **Keras/TensorFlow** to predict whether a bank customer is likely to churn (leave the bank) based on demographic and financial attributes.

## 📊 Project Overview
- **Architecture:** Artificial Neural Network (Dense Layers with Dropout and ReLU activation)
- **Problem Type:** Binary Classification (0 = Stay, 1 = Churn)
- **Accuracy:** ~98.75% on unseen test data
- **Optimization:** Dropout layers & EarlyStopping applied to prevent overfitting

## ⚙️ Tech Stack
- **Language:** Python
- **Frameworks & Libraries:** TensorFlow, Keras, Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn

## 📈 Model Performance
- **Training Accuracy:** 98.91%
- **Validation Accuracy:** 98.75%
- **Loss:** Binary Cross-Entropy (Train Loss: 0.0421 | Val Loss: 0.0328)

## 🚀 How to Run Locally

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/Bank-Customer-Churn-Predictor.git](https://github.com/your-username/Bank-Customer-Churn-Predictor.git)
   cd Bank-Customer-Churn-Predictor
   ```

2. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Notebook:**
   Open `notebooks/churn_prediction.ipynb` in Jupyter Notebook or Google Colab and execute all cells.
