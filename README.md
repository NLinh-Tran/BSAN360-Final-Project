# **Overview**
This project examines whether firm-level news sentiment and attention predict next-day stock returns or volatility for S&P 500 companies, and whether these effects differ across GICS sectors. The analysis focuses on short-horizon market reactions using returns, realized volatility, and news-based sentiment signals.

# **Research Questions**

### **1) Do news sentiment and attention predict next-day returns or volatility?**

**Approach**
- Correlation analysis between news/sentiment signals and next-day returns/volatility  
- OLS regression models predicting:
  - Next-day returns
  - Next-day realized volatility

**Key Findings**
- **News sentiment does not predict next-day returns**
  - Correlations are near zero
  - Return regressions show no meaningful explanatory power
- **News volume predicts next-day volatility**
  - Higher abnormal news intensity is associated with higher next-day volatility
  - The effect is statistically significant but economically small


### **2) Do news and sentiment effects differ across GICS sectors?**

**Approach**
- Sector-level next-day return/volatility distributions
- Sector-level event (news) intensity analysis
- Sector-specific OLS regression models

**Key Findings**
- **News effects vary meaningfully across sectors**
  - Cyclical and information-intensive sectors show stronger volatility responses
  - Defensive sectors exhibit tighter return distributions and weaker reactions
- **News attention explains only a small fraction of total volatility**
  - Firm news acts as an incremental rather than dominant volatility driver

# **Takeaways**
- Firm-level news sentiment does not generate return predictability
- News volume contains information about next-day volatility, though the economic impact is modest
- Sector characteristics shape how strongly stocks respond to firm-specific information
