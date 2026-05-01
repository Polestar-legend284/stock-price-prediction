# 📈 Stock Price Prediction - ML & DL Comparative Study

A comprehensive comparison of 9 Machine Learning and Deep Learning models for stock price prediction.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.0+-orange.svg)
![Keras](https://img.shields.io/badge/Keras-Deep%20Learning-red.svg)

## 🎯 Overview

This project evaluates and compares multiple ML/DL approaches for predicting stock prices, including traditional neural networks, LSTM, GRU, attention mechanisms, fuzzy logic, and genetic algorithm optimization.

## 📊 Models Implemented

| Rank | Model | R² Score | MSE |
|------|-------|----------|-----|
| 🥇 1st | GA-Optimized LSTM | **0.9332** | 0.000822 |
| 🥈 2nd | GRU + Fuzzy + Attention | 0.9306 | 0.003417 |
| 🥉 3rd | LSTM | 0.9151 | 0.001045 |
| 4th | GRU + Attention | 0.8959 | 0.004009 |
| 5th | LSTM + Attention | 0.8892 | 0.001363 |
| 6th | ANN (Baseline) | 0.8885 | 0.001372 |
| 7th | CNN + LSTM | 0.8588 | 0.005440 |
| 8th | Full Hybrid Model | 0.8306 | 0.002085 |
| 9th | Fuzzy + LSTM | 0.8035 | 0.002418 |

## ✨ Key Findings

- **GA-Optimized LSTM** achieved the best performance (93.32% R²)
- Simple, well-optimized models outperform complex hybrids
- Hyperparameter tuning matters more than architecture complexity
- Fuzzy logic alone didn't improve performance

## 📁 Dataset

| Property | Value |
|----------|-------|
| Stock | Apple Inc. (AAPL) |
| Period | March 2023 - March 2026 |
| Data Points | ~752 trading days |
| Feature | Closing Price |
| Window Size | 20 days → predict 1 day |
| Split | 80% train / 20% test |
| Source | Yahoo Finance (yfinance) |

## 🛠️ Technologies

- **Python** - Core language
- **TensorFlow/Keras** - Deep learning models
- **DEAP** - Genetic algorithm optimization
- **yfinance** - Stock data API
- **NumPy, Pandas** - Data processing
- **Matplotlib, Seaborn** - Visualization

## 🚀 Quick Start

```bash
# Install dependencies
pip install tensorflow keras numpy pandas yfinance matplotlib scikit-learn deap

# Run the notebook
jupyter notebook Stock_Prediction_Models.ipynb
```

## 📁 Project Structure

```
stock-price-prediction/
├── Stock_Prediction_Models.ipynb   # Main notebook with all models
├── VIVA_GUIDE_SOFT_COMPUTING.md    # Q&A preparation guide
└── README.md
```

## 🧠 Model Architectures

### LSTM (Long Short-Term Memory)
- Handles long-term dependencies
- Gates: Forget, Input, Output

### GRU (Gated Recurrent Unit)
- Simplified LSTM variant
- Faster training, similar performance

### Attention Mechanism
- Focuses on relevant time steps
- Improves sequence predictions

### Genetic Algorithm Optimization
- Evolves optimal hyperparameters
- Population-based search

## 🎓 Academic

- **Institution:** Vidyalankar Institute of Technology, Mumbai
- **Course:** Soft Computing
- **Student:** Dhruv Patil (23102A0026)

## 📄 License

MIT License
