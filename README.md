# Lab-4.2-Portfolio-Risk-Analysis-and-Stress-Testing
A Python-based Banking Portfolio Risk Analysis project using historical stock market data of HDFC Bank, ICICI Bank, and SBI. The project calculates daily returns, cumulative returns, annualised volatility, asset correlation, Value at Risk (VaR), and portfolio risk. 
Conclusion

- This project demonstrates the practical application of Python in banking portfolio risk analysis and financial risk management.

- Historical stock market data was collected using the Yahoo Finance (yfinance) library for three major Indian banking stocks:
  - HDFC Bank
  - ICICI Bank
  - State Bank of India (SBI)

- Historical price data covering 2023 to 2025 was used to analyse stock market performance and investment risk.

- Daily returns were calculated to measure the percentage change in stock prices from one trading day to another.

- Cumulative returns were calculated to understand the overall growth of investments over the selected period.

- Annualised volatility was calculated to measure the fluctuation and risk associated with stock returns.

- A correlation matrix and heatmap were developed to understand the relationship between the returns of different banking stocks.

- The analysis showed the following correlations:
  - HDFC Bank and ICICI Bank: 0.4604.
  - HDFC Bank and SBI: 0.3544.
  - ICICI Bank and SBI: 0.4422.

- These positive correlations indicate that the banking stocks have some common market movements but do not move identically.

- Historical Value at Risk (VaR) was calculated at 95% and 99% confidence levels.

- Individual stock VaR at the 95% confidence level:
  - HDFC Bank: 1.62%.
  - ICICI Bank: 1.54%.
  - SBI: 2.00%.

- At the 99% confidence level:
  - HDFC Bank: 3.29%.
  - ICICI Bank: 2.87%.
  - SBI: 3.54%.

- An equally weighted portfolio was created by allocating approximately 33.33% to each banking stock.

- Portfolio VaR results:
  - 95% confidence level: 1.31%.
  - 99% confidence level: 2.06%.

- The portfolio results demonstrate the potential benefits of diversification in reducing overall investment risk.

- Stress testing was performed using two hypothetical market scenarios:
  - Scenario 1: A 15% overall equity market decline.
  - Scenario 2: A 10% banking sector decline.

- Initial portfolio value was 3,262.27 units.
  - Scenario 1 portfolio value: 2,772.93 units.
  - Scenario 2 portfolio value: 2,936.04 units.

- The project provided practical knowledge of Python, Pandas, NumPy, Matplotlib, Seaborn, yfinance, financial modelling and quantitative risk measurement.

- Future improvements can include Monte Carlo simulation, alternative VaR methods, additional asset classes and more advanced portfolio optimisation techniques.

- Overall, this project demonstrates how quantitative financial analysis can help investors understand market risk, measure potential losses, evaluate diversification and make more informed investment decisions.
