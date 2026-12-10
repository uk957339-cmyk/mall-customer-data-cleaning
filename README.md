# Task 1 — Mall Customer Data Cleaning in Excel

This project uses the 200-row Mall Customer Segmentation dataset. Open `Mall_Customers_Cleaned.xlsx` in Excel to view the source records, the formula-driven cleaned data, and the quality-check summary.

| Sheet | Contents |
| --- | --- |
| Raw Data | Original five columns and 200 customer records |
| Cleaned Data | Standardized headers and typed values |
| Summary | Record counts, blank cells, repeated customer IDs, and the spending-score range check |

## Cleaning steps and results

- Renamed the five headers to `customer_id`, `gender`, `age`, `annual_income_kusd`, and `spending_score`.
- Used Excel `TRIM` and `PROPER` to standardize the gender text. Used `TRIM` and `VALUE` to produce numeric IDs, ages, incomes, and spending scores.
- Found zero missing cells, zero exact duplicate rows, and zero repeated customer IDs. All spending scores were within the documented 1–100 range. All 200 records were retained.
- Annual income is expressed in thousands of US dollars. The source has no date field.

[Original Kaggle listing](https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python) · [Source CSV mirror](https://github.com/roma-glushko/kaggle-mall-customer-segmentation/blob/master/data/Mall_Customers.csv)
