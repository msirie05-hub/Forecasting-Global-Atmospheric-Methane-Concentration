
# Forecasting Global Atmospheric Methane Concentration

## Project Overview
This project investigates long-term trends and seasonal patterns in global atmospheric methane (CH4) concentrations using time series analysis.

The objective is to develop a Seasonal Autoregressive Integrated Moving Average (SARIMA) model to forecast monthly methane concentrations and evaluate its forecasting performance.

Completed as an individual final project for PSTAT 174 (Time Series Analysis) at the University of California, Santa Barbara.

## Dataset
Monthly global atmospheric methane concentration data obtained from the NOAA Global Monitoring Laboratory.

- Time period: January 2008 – December 2024
- Frequency: Monthly
- Measurement: Parts per billion (ppb)
- Training period: January 2008 – December 2023
- Testing period: January 2024 – December 2024

Data source: [NOAA Global Monitoring Laboratory](https://gml.noaa.gov/ccgg/trends_ch4/)

## Methodology
- Exploratory time series analysis
- Additive seasonal decomposition
- Regular and seasonal differencing
- Stationarity and invertibility assessment
- Autocorrelation and partial autocorrelation analysis
- SARIMA model identification
- Maximum likelihood estimation
- AICc-based model selection
- Parameter significance assessment
- Residual diagnostic testing
- Out-of-sample forecasting
- Forecast accuracy evaluation

## Model Selection
Seven initial SARIMA candidate models were evaluated using the corrected Akaike Information Criterion (AICc).

The selected model was:

SARIMA(0,1,3)(0,1,1)[12]

The second nonseasonal moving average coefficient was constrained to zero to obtain a more parsimonious model.

## Residual Diagnostics
The selected model was evaluated using:

- Shapiro-Wilk normality test
- Box-Pierce test
- Ljung-Box test
- McLeod-Li test
- Residual ACF and PACF
- Yule-Walker estimation
- Normal Q-Q plots

The diagnostic tests found no significant evidence of remaining autocorrelation or squared-residual autocorrelation at the tested lags. However, the residuals did not satisfy the normality assumption.

## Forecasting Performance
The final model generated 12-month forecasts for 2024, accompanied by 80% and 95% prediction intervals.

| Evaluation Metric | Result |
|---|---:|
| Forecast Horizon | 12 months |
| AICc | 357.98 |
| Mean Error | -3.179 ppb |
| Mean Absolute Error (MAE) | 3.179 ppb |
| Root Mean Squared Error (RMSE) | 3.388 ppb |

## Key Findings
- Global atmospheric methane concentrations exhibited a persistent upward trend and annual seasonality.
- Regular and seasonal differencing reduced nonstationarity.
- The selected SARIMA model captured the overall trend and seasonal fluctuations.
- Forecasts consistently overestimated observed methane concentrations during the testing period.
- All 12 observed testing values fell within the nominal 95% prediction intervals.

## Limitations
- Residuals exhibited departures from normality.
- Forecasts demonstrated systematic upward bias.
- Forecast performance was evaluated using a single 12-month holdout period.
- The model relies on historical methane concentrations without incorporating external environmental predictors.

## Tools & Technologies
- R
- R Markdown
- SARIMA Modeling
- Statistical Time Series Analysis
- Data Visualization

## Project Report
[View Full Project Report (PDF)](Methane-Forecasting-Report.pdf)

## Author
Michael Irie
