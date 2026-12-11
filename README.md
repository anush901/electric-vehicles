# The Effect of Higher Gas Prices on Electric Vehicle Purchases in Washington State

> This project looks at whether higher gas prices are related to more people buying electric vehicles in Washington State. We will compare gas prices and EV title data from 2016 to 2025.
---

## Project Overview

Over the past ten years, gas prices in Washington State have gone up and down, while the number of electric vehicles has increased. We want to see if higher gas prices are connected to more EV purchases. We will use monthly gas prices and vehicle title records to compare how they changed over time.

- Objective: Compare monthly gas prices and electric vehicle purchases in Washington State from 2016 to 2025 to see if they are related.
- Domain: Transportation
- Key Techniques: Data cleaning, time series analysis, regression, and data visualization

---

## Project Structure

```
├── data/
│   ├── electric_Vehicle_Title_and_Registration_Activity_20261026.csv
│   ├── gasoline_prices.csv
│   └── CPIAUCSL.csv
├── code/
│   └── electric-vehicles.ipynb
├── report/
│   └── report.pdf
├── slides/
│   └── Do Higher Gas Prices Influence EV Purchases in Washington State.pdf
└── README.md
```

---

## Data

- Source: https://data.wa.gov/Transportation/Electric-Vehicle-Title-and-Registration-Activity/rpr4-cgyd/about_data 
- Description: Electric Vehicle Title and Registration Activity. This dataset has information about electric vehicle title and registration activity in Washington State. It starts with 1,926,507 rows and 33 columns, and after cleaning it in our notebook we have 399,463 rows and 12 columns.

- Source: https://www.eia.gov/dnav/pet/hist/LeafHandler.ashx?f=M&n=PET&s=EMM_EPMR_PTE_SWA_DPG
- Description: WA state gas prices data. This dataset has information about monthly gas prices in Washington State. We will compare them with electric vehicle registrations. The raw file has 283 rows and 5 columns, which we filtered down to the 120 months from 2016 to 2025.

- Source: https://fred.stlouisfed.org/series/CPIAUCSL
- Consumer Price Index (CPIAUCSL). This dataset from FRED has monthly U.S. Consumer Price Index values starting in 1947 (957 rows). We filtered it to the same 120 months from 2016 to 2025 so we could adjust gas prices for inflation.
---

## Analysis

Our data cleaning is in electric-vehicles.ipynb. For the EV title dataset, we filtered out registration renewals so we only kept title purchases (Original Title and Transfer Title), and kept both Battery Electric Vehicles (BEV) and Plug-in Hybrid Electric Vehicles (PHEV). Then we filtered the data to Washington State, kept only personal vehicles (Passenger and Truck), cleaned the sale dates for 2016 to 2025, removed duplicates and unneeded columns, and grouped the sales by month.

For the gas prices dataset (gasoline_prices.csv), we removed the extra header rows and empty columns, converted the dates and gas prices to the right formats, and filtered the dates to 2016 to 2025 so both datasets match by month.

---

## Results

We predict that there will be a correlation between higher gas prices and electric car sales. We predict that people tend to buy electric cars when gas prices are higher.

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
