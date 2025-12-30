# Neural-Network
## 💎 Diamond Price Prediction: 

## 📊 Overview
This project features a comprehensive implementation of a custom neural network using NumPy. It is designed to perform regression tasks, specifically predicting diamond prices based on the `diamonds.csv` dataset. The primary focus is exploring how different hyperparameters, optimization algorithms, and architectures affect model performance.

## ✨ Key Features
* **Custom Neural Engine**: A manual implementation of forward and backward propagation.
* **Multiple Activation Functions**: Support for **ReLU**, **Sigmoid**, **Tanh**, and **Linear** activations.
* **Advanced Optimizers**: Includes **Adam**, **RMSProp**, Mini-Batch Gradient Descent, and Batch Gradient Descent.
* **Data Preprocessing Pipeline**: Automated handling of categorical features (cut, color, clarity), duplicate removal, and feature scaling using `StandardScaler`.
* **Statistical Analysis**: Detailed scripts that evaluate model stability across different training/test splits and neuron counts.

## 🛠️ Project Structure & Experiments
The repository is organized into specialized modules for hyperparameter research:

| Module | Description |
| :--- | :--- |
| 🧠 `NeuralNetwork.py` | Core engine: Contains the `NeuralNetwork` class and all optimizer logic. |
| 🧪 `metody.py` | Compares optimization algorithms (Adam vs. RMSProp vs. GD). |
| ⚡ `rozne_funkcje_aktywacji.py` | Evaluates the impact of different activation functions on convergence. |
| 🔢 `liczba_neuronow.py` | Analyzes how hidden layer size affects MAE and RMSE metrics. |
| 📏 `podzial_dane_test_trening.py` | Tests model performance across various train/test split ratios. |
| 🧹 `preprocessed_data.py` | Handles data cleaning, encoding, and normalization. |


## 📈 Evaluation Metrics
The system automatically calculates and exports the following metrics to `.csv` or `.xlsx` files:
* **MAE** (Mean Absolute Error)
* **RMSE** (Root Mean Squared Error)
* **R² Score** (Coefficient of Determination)
* **MAPE** (Mean Absolute Percentage Error)
