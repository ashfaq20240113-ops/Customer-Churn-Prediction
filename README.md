# Customer Churn Prediction (Artificial Neural Network)

A Deep Learning project built with **TensorFlow/Keras** and **Scikit-Learn** to predict whether a telecom customer will churn (leave the company). 

This project demonstrates the full machine learning lifecycle: data preprocessing, feature engineering, building a Sequential Neural Network, and evaluating model performance.

# Project Workflow

1. Data Loading & Preprocessing:
   - Loaded the `Churn.csv` dataset using Pandas.
   - Handled categorical variables using One-Hot Encoding (`pd.get_dummies`).
   - Encoded the target variable (`Churn`) from 'Yes'/'No' to `1`/`0` using a lambda function.
   - Split the dataset into 80% training and 20% testing sets using `train_test_split`.

2. Model Architecture (ANN):
   - Built a Sequential Artificial Neural Network using **Keras**.
   - **Input Layer:** 32 neurons with ReLU activation.
   - **Hidden Layer:** 64 neurons with ReLU activation.
   - **Output Layer:** 1 neuron with Sigmoid activation (for binary classification).
   - **Optimizer:** Stochastic Gradient Descent (SGD).
   - **Loss Function:** Binary Crossentropy.

3. Training:
   - Trained the model for **200 epochs** with a batch size of 32.
   - Monitored training accuracy and loss per epoch.

# Results
The model achieved an accuracy of approximately 80%. 

# Tech Stack
- Language: Python
- Deep Learning: TensorFlow, Keras
- Data Manipulation: Pandas, NumPy
- Machine Learning Utilities: Scikit-Learn

# How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/ashfaq20240113-ops/Customer-Churn-Prediction.git
