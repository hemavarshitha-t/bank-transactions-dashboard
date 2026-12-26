# Bank Transactions Analysis Dashboard (2023)

![Dashboard](dashboard.png)

## Project Overview
Analyzed 2,512 bank transactions (Jan 2023 – Jan 2024) to understand
customer spending patterns by occupation, channel, location and month.

## Tools Used
- Excel: data exploration, formulas (COUNTA, MIN, MAX), pivot tables
- Power BI: Power Query data cleaning, KPI cards, bar/donut/line charts, slicers

## Data Cleaning
- Removed the PreviousTransactionDate column: every value was 11/4/2024,
  which is later than all transaction dates, indicating a data error.
- Verified row count, date range and amount range before analysis.

## Key Insights
1. Total spending was $747,556, with an average transaction of $297.59.
2. Students had the highest total spending ($205,786), driven by both the
   most transactions (657) and the highest average transaction ($313).
3. Channel usage is nearly equal: Branch 34.6%, ATM 33.2%, Online 32.3%,
   so the bank should keep investing in all three channels.
4. Spending was lowest in April (about $41K) and highest in September
   (about $73K), which is worth investigating further.
5. Transactions are spread evenly across US cities; Fort Worth had the most (70).

## Notes
This dataset appears to be simulated, so some patterns (e.g. students
outspending doctors) may not reflect real-world behavior. Findings should be
validated with real data before making business decisions.

## Next Steps
- SQL analysis of fraud signals (login attempts, unusual amounts)
- Python analysis of high-risk transactions

Dataset: "Bank Transaction Dataset for Fraud Detection" by Vala Khorasani (Kaggle)