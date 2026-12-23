# Revolut: what drove its growth

A study of how Revolut went from losing £107 million in 2019 to making £344 million in 2023. It covers the business model, five years of accounts and how UK customers spend. The work is a 23-page report and a Python notebook.

![Revenue, net profit and total income, 2019 to 2023](images/financial-performance.png)

## What we found

- **Revenue grew almost elevenfold in four years**, from £166 million in 2019 to £1.8 billion in 2023. It nearly doubled between 2022 and 2023.
- **2023 was the first year with a large profit.** The company lost money in 2019 and 2020, then roughly broke even for two years.
- **Income is spread out.** No single product or region brought in more than 30% of 2023 revenue. Fees made up about two thirds of it.
- **Card spending peaks in August and December.** Fuel and travel drive the summer peak. Retail drives the winter one.

![Average card spending by month, for each sector](images/spending-by-month-and-sector.png)

The report also covers competitors, a SWOT analysis, the challenges Revolut faces and our recommendations, mostly on fraud prevention and customer support.

## What's here

| File | What it is |
| --- | --- |
| [`report/Revolut_Analysis_Final_Report.pdf`](report/Revolut_Analysis_Final_Report.pdf) | The full report |
| [`revolut_analysis.ipynb`](revolut_analysis.ipynb) | The notebook, with every chart |
| [`data/revolut_financials.csv`](data/revolut_financials.csv) | Five years of figures from Revolut's accounts |

## Run it

```
pip install -r requirements.txt
jupyter notebook revolut_analysis.ipynb
```

The second half (revenue, customers, assets) runs with the data in this repo. The first half needs the daily card spending file, which isn't included. It comes from the Office for National Statistics series on Revolut debit card spending. Save it as `data/revolut_card_spending.csv` with the column names shown at the top of the notebook.

## Reading the spending charts

The card spending figures are an index, not pounds. They show how each group's spending changed over time. They don't show which age group or sector spends the most money.

## Team

Iseet Panja, Karthike Kambalapadu Eediga, Nodir Khamdamov and Abu Naser Md Muraduzzaman.

This is a student project. It isn't connected to Revolut and isn't financial advice.
