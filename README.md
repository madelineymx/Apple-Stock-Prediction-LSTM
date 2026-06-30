# Apple Stock Price Prediction using Machine Learning

## Project Overview

This project was developed as part of the **KIE4031 Machine Learning** course at Universiti Malaya.

The objective of this project is to predict the daily closing price of **Apple Inc. (AAPL)** using historical stock market data obtained from Yahoo Finance. Three machine learning models were implemented and compared:

- Linear Regression
- Simple Recurrent Neural Network (Simple RNN)
- Long Short-Term Memory (LSTM)

Among the three models, **Long Short-Term Memory (LSTM)** was selected as the proposed model due to its capability to capture long-term temporal dependencies in sequential financial data.

---

## Dataset

| Item | Description |
|------|-------------|
| Company | Apple Inc. (AAPL) |
| Stock Exchange | NASDAQ |
| Data Source | Yahoo Finance |
| Data Collection Library | yfinance |
| Time Period | 2 November 2023 – 1 November 2024 |
| Number of Trading Days | 252 |
| Prediction Target | Closing Price |

---

## Project Workflow

```
Historical Stock Data
        │
        ▼
Dataset Collection
        │
        ▼
Data Cleaning
        │
        ▼
Chronological 80:20 Train-Test Split
        │
        ▼
Min-Max Normalization
        │
        ▼
Sequence Generation
(Time Step = 50)
        │
        ▼
Model Development
 ├── Linear Regression
 ├── Simple RNN
 └── LSTM
        │
        ▼
Model Evaluation
(MSE, RMSE, MAE, MAPE, R²)
        │
        ▼
Performance Comparison
```

---

## Machine Learning Models

### Linear Regression
A conventional regression model used as the baseline model for comparison.

### Simple Recurrent Neural Network (Simple RNN)
A basic recurrent neural network capable of learning sequential information from historical stock prices.

### Long Short-Term Memory (LSTM)
An advanced recurrent neural network designed to capture both short-term and long-term temporal dependencies through memory cells and gating mechanisms. This model serves as the proposed prediction model in this project.

---

## Data Preprocessing

The following preprocessing procedures were performed before model development:

- Data cleaning
- Missing value verification
- Historical stock price visualization
- Chronological 80:20 training and testing split
- Min-Max normalization
- Sliding window sequence generation (50 trading days)

---

## Model Configuration

### Linear Regression

| Parameter | Value |
|----------|-------|
| Input Shape | (161, 50) |
| Model | Linear Regression |
| Optimizer | Not Applicable |
| Loss Function | Mean Squared Error |

### Simple Recurrent Neural Network (Simple RNN)

| Parameter | Value |
|----------|-------|
| Input Shape | (161, 50, 1) |
| Time Steps | 50 |
| Hidden Units | 50 |
| Dropout | 0.2 |
| Dense Layer | 1 |
| Optimizer | Adam |
| Learning Rate | 0.001 |
| Loss Function | Mean Squared Error |
| Maximum Epochs | 50 |
| Early Stopping | Yes |

### Long Short-Term Memory (LSTM)

| Parameter | Value |
|----------|-------|
| Input Shape | (161, 50, 1) |
| Time Steps | 50 |
| LSTM Layer 1 | 128 Units |
| LSTM Layer 2 | 64 Units |
| Dense Layer | 32 Units |
| Output Layer | 1 Unit |
| Dropout | 0.2 |
| Optimizer | Adam |
| Learning Rate | 0.0005 |
| Loss Function | Mean Squared Error |
| Maximum Epochs | 100 |
| Early Stopping | Yes |

---

## Evaluation Metrics

The prediction performance of all models was evaluated using the following regression metrics:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)
- Mean Absolute Percentage Error (MAPE)
- Coefficient of Determination (R²)

---

## Performance Comparison

| Model | MSE | RMSE | MAE | MAPE (%) | R² |
|------|------:|------:|------:|------:|------:|
| Linear Regression | 21.8065 | 4.6697 | 3.7712 | 1.6548 | 0.1265 |
| Simple RNN | 15.7072 | 3.9632 | 3.2161 | 1.4125 | 0.3708 |
| **LSTM** | **10.9128** | **3.3034** | **2.5810** | **1.1371** | **0.5629** |

The LSTM model achieved the best overall prediction performance by producing the lowest prediction errors and the highest coefficient of determination among the three models.

---

## Repository Structure

```
Apple-Stock-Prediction-LSTM
│
├── KIE4031 Machine Learning Assignment.ipynb
├── README.md
└── Figures
```

---

## Software Requirements

- Python 3.x
- Jupyter Notebook
- TensorFlow
- Keras
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- yfinance

---

## Installation

Install the required Python packages using:

```bash
pip install numpy pandas matplotlib scikit-learn tensorflow yfinance
```

---

## Running the Project

1. Clone this repository.

```bash
git clone https://github.com/your-username/Apple-Stock-Prediction-LSTM.git
```

2. Open the project folder.

3. Launch Jupyter Notebook.

```bash
jupyter notebook
```

4. Open the notebook:

```
KIE4031 Machine Learning Assignment.ipynb
```

5. Run all notebook cells sequentially.

---

## Summary of Findings

- Historical Apple stock prices were collected from Yahoo Finance.
- A chronological 80:20 train-test split was employed to preserve temporal order.
- A sliding window of 50 trading days was used to generate sequential input data.
- Three machine learning models were implemented and evaluated.
- LSTM achieved the best overall prediction performance with the lowest RMSE, MAE, MAPE, and highest R² value.
- The results demonstrate the effectiveness of LSTM for modelling sequential financial time-series data.

---

## Future Work

Possible improvements for this project include:

- Incorporating additional technical indicators.
- Using multiple stock features instead of only the closing price.
- Investigating Transformer-based time-series forecasting models.
- Evaluating the models on longer historical datasets.
- Extending the framework to multiple stocks and market indices.

---

## Author

**Madeline Yong Ming Xuan**

Bachelor of Electrical Engineering

Faculty of Engineering

Universiti Malaya

KIE4031 Machine Learning

2026