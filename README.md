# ENBD-Stock-Analysis
Stock price analysis using Python, SQL, Excel and Power BI
# ENBD Stock Price Analysis

This is a practice project where I analysed the daily share price of Emirates NBD from April 2022 to April 2026 (about 1,000 trading days). I wanted to see how the price moved, how risky it was and how much was being traded. I used Python, SQL, Excel and Power BI.

## What I did

1. Python: the data had dates in two different formats and the volume had letters in it (like 2.43M), so I cleaned that first and saved a clean copy. Then I worked out daily returns, 50 and 200 day moving averages, volatility and drawdown, and made charts.
2. SQL: I loaded the clean data into MySQL and wrote queries for daily return, moving average, yearly summary, best days, drawdown and volume spikes.
3. Excel: I made a summary sheet with the main numbers, a pivot table and a price chart.
4. Power BI: I built a 2 page dashboard with cards, line charts and a date filter.

## What I found

- The price went from AED 15.00 to AED 28.05, which is about +87%.
- It peaked at AED 37.00 on 23 Feb 2026 and then fell about 29%.
- Volatility was around 12% in mid 2024 but rose to about 65% by April 2026.
- Best day was +9.34% (16 Dec 2024) and worst day was -9.29% (29 Jan 2025).
- About 47% of days were up days and 43% were down days. The rest were unchanged.

## Dashboard

![Power BI dashboard](powerbi_overview.png)

Dashboard file: [enbd_dashboard.pbix](data/enbd_dashboard.pbix) (needs Power BI Desktop to open)

## Charts from Python

![Price with moving averages](price_ma.png)
![Drawdown](drawdown.png)
![Volatility](volatility.png)

Notebook: [enbd_analysis.ipynb](data/enbd_analysis.ipynb)

## SQL

![Yearly summary](sql_yearly_summary.png)

Queries: [02_analysis_queries.sql](data/02_analysis_queries.sql)

## Excel

![Excel summary](Excel_Summar_KPI.png)

## What I learned

I got better at using window functions like LAG in SQL, and I learned how to write simple DAX measures in Power BI.

## Files

The raw and cleaned data files are in the [data](data) folder.

This is only a practice project, not investment advice.
