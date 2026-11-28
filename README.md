# Bank Loan Analysis 2021

Analysis of 38,576 bank loans issued in 2021: loan performance, what drives defaults,
and an interactive Power BI dashboard.

**Course:** Advanced Data Analysis with Python, Broadway Infosys
**Author:** Anup Katuwal

## Tools
- **Python** (pandas, matplotlib): cleaning, feature engineering, analysis, charts
- **Power BI**: interactive dashboard with DAX measures

## Project structure

    data/
      financial_loan_data.xlsx      raw data
      financial_loan_clean.csv      cleaned data used by Power BI
    charts/                         charts exported from the notebook
    images/                         dashboard screenshot
    loan_analysis_2021.ipynb        full Python analysis (Steps 1-11)
    loan_dashboard.pbix             Power BI dashboard

## Process
1. **Load** the raw Excel file
2. **Inspect** data quality: missing values, duplicates, messy text, outliers
3. **Clean**: trim spaces, standardize categories, fill missing job titles, drop unused columns
4. **Feature engineering**: good/bad flag, term and employment as numbers, income bands, net return
5. **KPIs**, **good vs bad loans**, **monthly trends**, **risk drivers**, **geography**
6. **Export** clean data and build the Power BI dashboard

## Key findings
- **38,576 loans**, **$435.8M funded**, **$473.1M received**
- **13.8% of loans went bad**, losing **$28.2M** (43% of what was lent to them)
- Applications grew **+85%** from January to December; the bad loan rate stayed between 11.6% and 15.1%
- **Grade** is the strongest risk signal: A = 5.7% bad, G = 31.3% bad
- **60-month** loans go bad twice as often as 36-month loans (22.3% vs 10.7%)
- **Small business** loans are the riskiest purpose (25.6%)
- **Nevada (20.9%)** and **Florida (17.3%)** have the highest bad loan rates

## Recommendations
1. Tighten approval or pricing for grades E–G and 60-month terms
2. Add stricter checks on small business loans
3. Review lending rules in Florida and Nevada

## Power BI dashboard
![Dashboard](images/dashboard_summary.png)

**DAX measures:** Total Applications, Total Funded, Total Received, Net Return, Avg Interest Rate,
Avg DTI, Bad Loans, Bad Loan %, Good Loans, Good Loan %, Bad Loan Funded, Bad Loan Received.
Slicers for grade, term, purpose and state filter every visual.

## Python charts
![Good vs bad loans](charts/01_good_vs_bad.png)
![Monthly trends](charts/02_monthly_trends.png)
![Risk drivers](charts/03_risk_drivers.png)
![Loans by state](charts/04_states.png)

## How to run
1. `pip install pandas matplotlib openpyxl jupyterlab`
2. Open `loan_analysis_2021.ipynb` and run all cells
3. Open `loan_dashboard.pbix` in Power BI Desktop. If the data path differs on your machine,
   update it in **Transform data → Data source settings** to point at `data/financial_loan_clean.csv`.
