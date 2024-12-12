# ADF Test: Stationary - These valuse are of 5 min ohlc for whole 10 year data and returns of 5 min
P-value: 0.0000

# Stationarity Analysis Summary
## Key Findings
- **Stationarity**: Stationary
- **P-value**: 0.0000
- **ADF Test Statistic**: -36.2506
- **Critical Values**:
  - 1%: -3.4304
  - 5%: -2.8616
  - 10%: -2.5668

## Statistical Properties
- Mean: 0.000001
- Std Dev: 0.000488
- Skewness: -11.097596
- Kurtosis: 3054.786938

## Modeling Implications
1. Use raw returns
2. Direct modeling possible

For 10 year data set - 

<img width="1059" alt="Screenshot 2024-12-12 at 4 12 48 PM" src="https://github.com/user-attachments/assets/4f1c7733-d944-42f8-b21e-a5597ca86604" />

<img width="1074" alt="Screenshot 2024-12-12 at 4 13 42 PM" src="https://github.com/user-attachments/assets/c47ffc52-da8b-481a-a2fc-ca7c70ab4070" />


For different sub serieses we have these values - 

<img width="752" alt="Screenshot 2024-12-12 at 4 17 58 PM" src="https://github.com/user-attachments/assets/eb8287f6-c562-4db7-af31-0e6f258151de" />


Key Learnings - 
* We can proceed to the ARIMA model without differencing.
* We can add features like Skewness and Kurtosis and std deviation and mean with different periods as they are changing so much.