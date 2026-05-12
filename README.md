# Data Bootcamp Final Project executive summary

# Wikipedia Attention Shocks and Stock Volatility Prediction

### Team Members
Brian, Zien

### Topic
Wikipedia Attention & Stock Volatility  
A Case Study on Tesla, Inc. (TSLA), 2020–2025


## Executive Summary

### 1. Introduction
This project investigates the intersection of behavioral economics and financial forecasting. We explore whether "public attention"—quantified by Wikipedia pageview volatility—serves as a predictive signal for stock market risk. Focusing on **Tesla, Inc. (TSLA)**, we test the hypothesis that sudden spikes in information-seeking behavior (Attention Shocks) precede periods of elevated market volatility. Our goal was to build a classification model to predict whether the next-day realized volatility would exceed its 5-day moving average.

### 2. Data Description
The study utilizes a merged dataset (n=1,493 observations) from January 2020 to December 2025:
* **Financial Data:** Retrieved via the `yfinance` API, including adjusted closing prices, daily returns, trading volume, and calculated realized volatility.
* **Attention Data:** Daily pageview counts for the "Tesla, Inc." Wikipedia article sourced from the `Wikimedia REST API`.
* **Feature Engineering:** Key features include `attention_spike` (a binary flag for abnormal view increases), `volume_change`, and lagged financial indicators.

### 3. Models and Methods
We implemented a range of machine learning models to handle the binary classification task:
* **Baseline:** Logistic Regression.
* **Ensembles:** Random Forest, Gradient Boosting, and XGBoost.
* **Neural Networks:** Multi-Layer Perceptron (MLP).
The workflow included rigorous Exploratory Data Analysis (EDA) to validate feature correlations, standard scaling for normalization, and **5-fold Cross-Validation** to assess model stability.

### 4. Results and Interpretation
* **Performance:** The **Logistic Regression** model outperformed more complex architectures, achieving a **Test ROC-AUC of 0.653** and a **Cross-Validation ROC-AUC of 0.633**.
* **Interpretation:** Complex models like XGBoost and MLP showed signs of overfitting on the noisy financial data. The success of the simpler Logistic Regression suggests a linear but modest relationship between attention spikes and market risk.
* **Feature Importance:** The `attention_spike` variable proved more informative than raw pageview counts, confirming that the *rate of change* in interest is the primary driver of the signal.

### 5. Conclusion and Next Steps
The project demonstrates that Wikipedia attention shocks provide a statistically significant, albeit moderate, signal for short-term risk forecasting. 
* **Key Takeaway:** Behavioral data from Wikipedia is a valuable "Alternative Data" source that complements traditional market variables.
* **Future Work:** Next steps include expanding the analysis to a broader tech sector (S&P 500), incorporating social media sentiment analysis (Twitter/X), and experimenting with LSTM networks for better time-series dependency capture.

---

##  Repository Structure
Per project requirements, the code and analysis are separated into dedicated notebooks:

* `DataBootCamp_Final_code.ipynb`: Data ingestion, cleaning, and visual exploration of attention-volatility trends, and also feature engineering, model training, hyperparameter tuning, and performance metrics.
* `DataBootCamp_Final_slide.pptx`: The final summary presentation.
* `README.md`: Project executive summary and overview.

