# The Effect of Higher Gas Prices on Electric Vehicle Purchases in Washington State

> This project looks at whether higher gas prices are related to more people buying electric vehicles in Washington State. We will compare gas prices and EV title data from 2016 to 2025.
---

## Project Overview

Over the last 10 years, Washington State’s gas prices have varied while the registration of electric vehicles has continued to rise. In this analysis we check for a relationship between gas prices and registration of electric vehicles. To do this we analyze monthly data between 2016 and 2025.

This analysis will investigate several questions:

1. What is the correlation between monthly EV registrations and gas prices once prices are adjusted for inflation?
2. Do EV purchases change with current gas prices, or are they delayed?
3. Do gas prices have an effect on purchases of BEVs versus PHEVs?
4. Do previous months’ gas prices improve forecasts of future EV registrations?

- Objective: This project evaluates the relationship between gas prices and registration of electric vehicles (EVs) in Washington State between January 2016 and December 2025.
- Domain: Transportation
- Key Techniques: Data cleaning, time series analysis, correlation analysis, regression, distributed-lag analysis, robustness checks, out-of-sample forecasting, and data visualization

---

## Project Structure

```
├── data/
│   ├── electric_Vehicle_Title_and_Registration_Activity_20261026.csv
│   ├── gasoline_prices.csv
│   └── CPIAUCSL.csv
├── code/
│   └── electric_vehicles.ipynb
├── report/
│   └── report.pdf
├── slides/
│   └── Do Higher Gas Prices Influence EV Purchases in Washington State.pdf
└── README.md
```

---

## Data

- Source: https://data.wa.gov/Transportation/Electric-Vehicle-Title-and-Registration-Activity/rpr4-cgyd/about_data
- Description: Electric Vehicle Title and Registration Activity: This dataset is available on the Washington State Open Data Portal (Washington State Department of Licensing, 2026). The original file consists of 1,926,507 rows and 33 columns with variables such as vehicle type (Battery Electric Vehicle [BEV] or Plug-in Hybrid Electric Vehicle [PHEV]), sale status (new/used), cost of vehicle, available electric range, and 2019 HB 2042 tax incentive eligibility. Since the original file contains information on both new and used vehicles as well as vehicle registration renewals, we extracted original title records for new passenger cars and trucks sold in Washington State between January 1, 2016 and December 31, 2025, and removed duplicates. From 258,681 rows we computed the 120 monthly totals of EV, BEV and PHEV sales.

- Source: https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?f=M&n=PET&s=EMM_EPMR_PTE_SWA_DPG
- Description: Washington State Gas Prices: Monthly regular retail gas prices in Washington were collected by the U.S. Energy Information Administration (2026). The original file has 283 rows and 5 columns which we converted into 120 monthly average gas prices for the years 2016 to 2025.

- Source: https://fred.stlouisfed.org/series/CPIAUCSL
- Description: Consumer Price Index (CPIAUCSL): U.S. Consumer Price Index values as published by FRED (U.S. Bureau of Labor Statistics, 2026) with data commencing in 1947 (957 rows) were restricted to the same 120 months to adjust the gas prices.


---

## Analysis

We used a diagnostic strategy and completed all work in electric_vehicles.ipynb in Python. This included using Pandas and NumPy to clean and merge data, Matplotlib and Seaborn to create graphs, and statsmodels to run regressions and other statistical tests. To deal with the Washington EV file being over 400 MB, too large to upload to GitHub, we created cleaned monthly CSVs and placed them in our data/ folder, and included the links to download the original files in our README for users to re-run our steps.

Our dependent variable (y) is the monthly number of Washington State EV registrations (total_ev), broken down into BEVs (bev) and PHEVs (phev). Our independent variables (X) include monthly WA regular gas prices, CPI and WA real gas prices. Starting from 1,926,507 raw WA DOL records, we kept Original Title records of new passenger cars and trucks in WA, BEV or PHEV, for the time period 2016-01-01 to 2025-12-31, removed duplicates (258,681 records, 13 columns), then aggregated them to 120 monthly records. We then filtered the EIA gas price file and FRED CPIAUCSL file for the same 120 months, and calculated real gas prices as Real Gas Price = Nominal Gas Price x (CPI in Dec. 2025 / Monthly CPI). Finally we merged the records together on the date with no missing values.

We calculated summary statistics and created a dual-axis line chart comparing monthly real gas prices to total EV registrations. We calculated a correlation matrix for total EVs, BEVs, PHEVs, nominal and real gas prices, and CPI. Additionally, we looked at correlations on percentage change on a monthly and yearly basis, as well as 1-, 2-, and 3-month lags for gas prices.

We estimated five regression models (M0 to M4) sequentially using 114 monthly observations (excluding initial observations and lags) to evaluate the change in the coefficient for real gas price when adding other control variables:
-M0 (Levels, no controls): Baseline model comparing the level of real gas prices with the level of EV registrations.
-M1 (Logarithmic, no controls): Both variables were converted to logs, giving the coefficient value as percentage change in EV registrations given a 1% change in real gas price.
-M2 (Trend and seasonality): Month dummy variables and a quadratic time trend were added to the model.
-M3 (Event controls): Indicators for relevant policies and events, such as COVID-19, WA HB 2042, and changes in federal EV policy were added.
-M4 (Event controls and supply proxy): In addition to the variables in M3, a proxy variable for monthly supply of EVs was added. Here we used HAC standard errors and assessed the adjusted R-squared and the Durbin-Watson statistic.

We used BIC to compare models with various lag structures of real gas price up to 6 months to investigate the possible delayed response of EV sales to gas prices. We ran another 9 checks, using HAC standard errors, for baseline real gas prices, nominal gas prices, BEVs, PHEVs, a 1-month lag of real gas prices, a 3-month average of real gas prices, excluding observations between March 2020 and December 2021, ending the sample before July 2025, and beginning the sample in January 2018. Finally we did a prediction exercise using the 36 months from January 2023 to December 2025, using three methods to forecast one month ahead: a seasonal-naive method (value of the same month of previous year), a method with a trend and month dummy, and a method adding gas price of the previous month. RMSE, MAE, and MAPE were used to measure forecast error on the full 36 months, as well as excluding the final 3 months of 2025.

### How to Rerun the Analysis

1. Download the three raw datasets from the links in the **Data** section above and save them to a local folder on your computer.
2. Open `code/electric_vehicles.ipynb` in Jupyter Notebook.
3. In the data-loading cell (and the save-cleaned-data cell if needed), update the file paths to match the local folder where you saved the three CSV files.
4. Run all cells in order from top to bottom.
---

## Results

Across the 120 months, the correlation with EV registrations was 0.749 for nominal gasoline prices and 0.520 for inflation-adjusted gasoline prices. CPI was also positively correlated with EV registrations (r = 0.875). The correlation between monthly growth rates was much weaker (r = 0.101), compared with yearly growth rates (r = 0.412).

Real gas prices in a logarithmic model with HAC standard errors on 114 months had a coefficient of 3.877 with no other controls, but became 1.371 with HAC SE = 0.248, p < 0.001 (adjusted R² = 0.907, Durbin–Watson = 1.884) with time, seasonal, policy, and supply variables. A 10% increase in real gasoline prices was associated with approximately a 13.96% increase in monthly EV registrations, holding the included controls constant. Based on BIC lag selection, no gas price lags were included in the model (BIC = 99.463). Additional robustness tests (9 tests in total) confirmed similar findings, ranging from 1.002 to 1.664, including for both BEVs (1.374) and PHEVs (1.087).

The seasonal-naive model performed best over the full 36-month forecast period (RMSE = 1,475.5, MAE = 1,156.9, MAPE = 30.6%). The model with lagged gasoline prices performed best when the final three months were excluded (RMSE = 1,115.1, MAE = 926.2, MAPE = 20.9%). Overall, higher real gas prices are positively associated with EV registrations, along with other general effects and policy variables.

Several limitations should be considered when interpreting these findings. First, the study uses monthly state-level registration data rather than individual purchasing records. Second, EV adoption is influenced by other factors, including vehicle prices, government incentives, electricity costs, charging infrastructure, technological improvements, and vehicle availability. Finally, the study covers ten years, with 114 observations used in the final regression. The results support an association, not a direct causal relationship.

---

## Authors

- Polina Dimitryuk

- Anush Kallugadde

- Wren Todd

---

## License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## Acknowledgements

- Tools/libraries used: Python, Pandas, NumPy, Matplotlib, Seaborn
- Papers referenced:
- Bhardwaj, R. (2024). The effect of gasoline prices on electric vehicle sales [Undergraduate capstone project, San José State University]. https://www.google.com/search?q=https://github.com/richieb1/gas-prices-ev-sales
- Bushnell, J. B., Muehlegger, E., & Rapson, D. S. (2022). Energy prices and electric vehicle adoption (NBER Working Paper No. 29842). National Bureau of Economic Research. https://www.google.com/search?q=https://doi.org/10.3386/w29842
