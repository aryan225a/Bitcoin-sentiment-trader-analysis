# 📊 Bitcoin Market Sentiment vs Trader Performance Analysis

## 📌 Overview
This project analyzes the relationship between **Bitcoin market sentiment (Fear & Greed Index)** and **trader performance** using real-world trading data from Hyperliquid.

The objective is to uncover behavioral patterns and derive insights that can help in building smarter trading strategies.

---

## 📂 Datasets Used

### 1. Bitcoin Fear & Greed Index
- Daily market sentiment classification:
  - Extreme Fear
  - Fear
  - Neutral
  - Greed
  - Extreme Greed

### 2. Historical Trader Data (Hyperliquid)
- Trade-level data including:
  - Execution price
  - Trade size
  - Buy/Sell side
  - Profit & Loss (PnL)
  - Fees
  - Position size

---

## ⚙️ Methodology

1. **Data Preprocessing**
   - Converted timestamps to date format
   - Merged datasets on common date
   - Removed missing sentiment records

2. **Feature Engineering**
   - Profit indicator (win/loss)
   - Fee percentage
   - Trade size categories

3. **Exploratory Data Analysis (EDA)**
   - Profitability across sentiment
   - Win rate analysis
   - Trading volume trends
   - Buy vs Sell behavior
   - Risk exposure (position size)
   - Asset-level performance
   - Correlation analysis

---

## 📊 Key Insights

- Trading activity is highest during **Fear conditions**, indicating increased participation during volatile markets.
- **Greed markets yield the highest average profits**, while Fear also provides opportunities due to volatility.
- Profit distribution is highly skewed, with a small number of trades contributing most of the gains.
- Win rates improve with positive sentiment, with **Extreme Greed showing the highest success rate**.
- Traders take larger and riskier positions during extreme sentiment conditions.
- Trading fees are strongly correlated with trade size but do not significantly impact profitability.
- Profitability varies across different cryptocurrencies, highlighting the importance of asset selection.
- No strong linear relationship exists between features and profit, indicating complex market dynamics.
- No trades were recorded during **Extreme Fear periods**, suggesting reduced participation during extreme panic.

---

## 📈 Conclusion

Market sentiment significantly influences trading behavior, activity levels, and risk-taking patterns. However, profitability depends on multiple interacting factors such as timing, strategy, and asset selection rather than any single variable.

Effective trading strategies should incorporate:
- Sentiment awareness
- Risk management
- Asset-specific decision making

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

---

## 📎 Notebook

You can view the complete analysis here:
👉 [[Colab Notebook Link](https://colab.research.google.com/drive/1rjU1TIxBuYPKXdAVMIGKJMIXzFb7z-ox?usp=sharing)]

---

## 👤 Author

**Tejasvi Aryan**  
