# Bangladesh Food Prices Analysis

How did retail prices of rice, lentils, palm oil and wheat flour change in Bangladesh between 2010 and 2023, and which was the most volatile?

My first original data project, built entirely on a phone with Kaggle notebooks, pandas and seaborn.

**Notebook:** [Run it on Kaggle](https://www.kaggle.com/code/casualmahir/notebook7b3500a8bb)

**Data:** [Bangladesh Food Prices (WFP data, CC0)](https://www.kaggle.com/datasets/usmanlovescode/bangladesh-food-prices-dataset)

## Key findings

**1. Mid-2020 to Nov 2023: big rises in flour, lentils and palm oil. Rice stayed steady.**

| Commodity | Price change* | Month-to-month swing** |
|---|---|---|
| Wheat flour | +83.7% | 3.6% |
| Lentils (masur) | +44.6% | 2.7% |
| Oil (palm) | +37.6% | **4.8%** |
| Rice (coarse) | +8.6% | 2.7% |

**2. 2010 to mid-2020: much calmer.** No price rose by more than about 21%.

| Commodity | Price change* | Month-to-month swing** |
|---|---|---|
| Wheat flour | +21.4% | 3.2% |
| Rice (coarse) | +9.7% | 3.6% |
| Oil (palm) | +0.5% | 2.6% |
| Lentils (masur) | -19.6% | **3.8%** |

\* Average of the first 12 months compared with the average of the last 12 months of each period.

\** Standard deviation of the month-to-month % change in the average price.

**3. Most volatile:**
- Before mid-2020 it was lentils.
- After mid-2020 it was palm oil, with a peak around May 2022.
- Rice was the steadiest staple after mid-2020 (coefficient of variation 5.5%, against 16% to 27% for the others). Before 2020, rice moved about as much as the other commodities.

**4. Seasonality is weak.** Prices stay within about 3% of their yearly average. Rice and wheat flour are cheapest from May to August. Rice is dearest in October and November, and flour in February and March. Lentils peak in January and February.

## The question changed during the project

I first wanted to include potatoes. **Potatoes are not in this dataset**, so I analyzed the four staples that are: rice, lentils, palm oil and wheat flour.

## Data

- Source: World Food Programme (WFP) food prices for Bangladesh, as published on Kaggle. Licence: CC0 (Public Domain).
- 11,692 rows covering 1998 to 2023, 74 markets.
- I analyze **retail** prices from January 2010 to November 2023. Prices are in BDT per kg (palm oil: per litre).
- The CSV is not included in this repo. Open the notebook on Kaggle, where the dataset is attached.

## Method

1. **Fix the file.** An extra row of codes under the headers made every column text. I removed it and converted dates and prices to proper types.
2. **Choose the data.** I kept retail prices for four commodities with consistent units, and found no duplicates or impossible prices.
3. **Split into two periods.** In July 2020 the data changes completely. Before it, there are six division-level markets (flagged "actual"). After it, there are about 66 district (Sadar) markets (flagged "aggregate"). They share no markets, so I analyzed them separately and **never joined them into one line**.
4. **Clean the 2010 to mid-2020 data.**
   - In April 2020 only one division reported rice, at an extreme value. I blank any month with fewer than 4 of the 6 divisions reporting, then interpolate.
   - From September to November 2017, three divisions show flat, repeated rice values about 40% below the other three. I treated these as missing and interpolated.
   - These two fixes cut rice's month-to-month swing from 8.7% to 3.6%. The "most volatile" rice result I first saw was caused by data errors.
5. **Fix the markets for mid-2020 to 2023.** For each commodity I keep only markets that report in at least 37 of 41 months (30 for rice). This stops the average from changing just because different markets report each month.
   - Panels: lentils 26 markets, palm oil 43, wheat flour 34, rice 7.
   - Rice sensitivity test: with 3, 7 or 36 markets, rice rises between 7.7% and 8.9%, so the result holds.
6. **Measure.** Volatility, price change, a seasonality index, and charts made with seaborn.

## Limitations

- **Prices are nominal.** They are not adjusted for inflation, so part of every rise is general inflation.
- **The two periods are not directly comparable.** They use different markets and collection methods, and they differ in length (about 10 years and 3.4 years). Compare commodities within a period, not across periods.
- **Rice after mid-2020 rests on 7 markets.** The sensitivity test supports the result, but the panel is small.
- **The data shows what happened, not why.** I make no claims about causes.
- Volatility here means month-to-month changes in the average price. The coefficient of variation also includes the overall trend.

## Files

- `bangladesh-food-prices-analysis.ipynb`: the full analysis, with all outputs and charts.

## About

Built by Farhan Azad Mahir as part of my [mobile-first AI/ML roadmap](https://github.com/casualmahir/mobile-ai-roadmap), working toward job-ready AI/ML skills by 2028. This is the first project after finishing CS50P, CS50AI and Kaggle's Pandas, Data Cleaning and Data Visualization courses.
