# Stock Price Prediction
A beginner-friendly data science project that analyzes and predicts stock closing prices using Deep Learning with an LSTM (Long Short-Term Memory) model built on TensorFlow.

---

## Project Description
This project explores historical S&P 500 stock price data to:
- Analyze price trends over time for major companies
- Visualize open/close prices and trading volume
- Build a Deep Learning prediction model using **LSTM**
- Split data into training and testing sets to evaluate model performance

The dataset used is `all_stocks_5yr.csv` which contains daily stock price data for S&P 500 companies including Open, High, Low, Close, and Volume columns.

---

## Libraries Used
| Library | Purpose |
|---|---|
| `Pandas` | Loading and manipulating data (DataFrames) |
| `NumPy` | Fast numerical computations |
| `Matplotlib` | Plotting and visualizing data |
| `Seaborn` | Beautiful statistical visualizations |
| `Scikit-learn` | Data preprocessing (MinMaxScaler) |
| `TensorFlow / Keras` | Building and training the LSTM model |

---

## Project Structure
```
stock-price-prediction/
│
├── all_stocks_5yr.csv            # Dataset
├── stock_price_prediction.ipynb  # Main notebook
└── README.md                     # You are here!
```

---

## Key Concepts Used
- **DataFrame** → table structure to store and analyze data
- **MinMax Scaling** → normalizing price data to the range [0, 1]
- **Sliding Window** → creating 60-day sequences as input features
- **Train/Test Split** → splitting data (95% train, 5% test) to evaluate the model
- **LSTM(units, return_sequences)** → deep learning model for sequential time series data
- **Dropout** → regularization technique to prevent overfitting
