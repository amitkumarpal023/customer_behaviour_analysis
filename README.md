# Customer Shopping Behavior Analysis

A retail business intelligence portfolio project using Python, SQL (MySQL 8+) and Power BI to explore customer shopping patterns, product category performance, purchase amount, reviews, subscriptions, promotions, seasons, payment methods and shipping preferences.

## Business Problem

A leading retail company wants to better understand customer shopping behaviour to improve sales, customer satisfaction and long-term loyalty. The analysis explores demographic and product-category patterns alongside contextual variables such as discounts, reviews, seasons and payment preferences.

**Overarching business question:** How can the company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?

## Project Objectives

1. Prepare and profile the supplied customer dataset using Python.
2. Use SQL to analyse customer segments, purchase value, category performance, promotions, loyalty indicators and purchase preferences.
3. Communicate results in an interactive Power BI dashboard.
4. Document findings, limitations and business recommendations.
5. Maintain a reproducible, well-structured GitHub repository.

## Dataset at a Glance

| Metric | Result |
|---|---:|
| Customer records | 3,900 |
| Original columns | 18 |
| Unique customer IDs | 3,900 |
| Locations | 50 |
| Total purchase amount | $233,081 |
| Average purchase amount | $59.76 |
| Average available review rating | 3.75/5 |
| Missing review ratings | 37 |

The provided file has one row per unique customer ID. It should be treated as a customer-record snapshot, not a dated transaction fact table.

## Key Findings

- **Category:** Clothing contributes $104,264 (44.7%) of the total purchase amount and has the largest record count.
- **Age group:** 46-55 has the highest observed purchase amount ($45,619).
- **Season:** Fall has the highest season-labelled purchase amount ($60,018); this is not a year-over-year seasonal trend.
- **Subscription:** 27.0% of records are marked subscribed.
- **Data quality:** No exact duplicate rows or duplicate customer IDs were detected. 37 review ratings are missing and are retained as NULL.

These are descriptive associations, not proof of causality.

## Tools

- Python: pandas, numpy, matplotlib
- SQL: MySQL 8+
- Visualization: Power BI Desktop

## Repository Structure

```text
Customer_Shopping_Behavior_Analysis/
├── README.md
├── data/
│   ├── raw/
│   │   └── customer_shopping_behavior_raw.csv
│   └── processed/
│       ├── customer_shopping_behavior_cleaned.csv
│       ├── data_quality_report.csv
│       └── summary_by_*.csv
├── python/
│   └── analyze_customer_shopping.py
├── sql/
│   └── customer_shopping_behavior_analysis.sql
├── dashboard/
│   └── Customer_Behavior_Dashboard.pbix
├── documentation/
│   ├── Customer_Shopping_Behavior_Analysis_Report.docx
│   └── data_dictionary.csv
├── presentation/
│   └── Customer_Shopping_Behavior_Analysis_Presentation.pptx
└── images/
    ├── revenue_by_category.png
    ├── revenue_by_age_group.png
    └── subscription_split.png
```

## Run the Python Analysis

From the repository root:

```bash
pip install pandas numpy matplotlib
python python/analyze_customer_shopping.py
```

The script creates a standardised dataset, a data quality report and grouped analysis CSVs in `data/processed/`.

## Run the SQL Analysis

1. Open MySQL Workbench or another MySQL client.
2. Execute `sql/customer_shopping_behavior_analysis.sql`.
3. Import `data/processed/customer_shopping_behavior_cleaned.csv` into the `customer_shopping_behavior` table using the matching column order.
4. Run the business queries in the SQL script.

## Open the Power BI Dashboard

Open `dashboard/Customer_Behavior_Dashboard.pbix` in Power BI Desktop. If prompted, reconnect the source to the processed CSV or the corresponding MySQL table, refresh the model, and validate the measures and slicer interactions before publishing.

## Limitations

- No transaction date: month-over-month and year-over-year trends cannot be calculated.
- No sales channel: online vs offline comparisons cannot be made.
- No quantity or transaction ID: units sold and order counts cannot be reliably derived.
- No cost, margin or returns: profitability and ROI cannot be calculated.
- `Discount Applied` and `Promo Code Used` are identical in this dataset; separate effects cannot be estimated.
- Customer records are not a substitute for longitudinal purchase histories. Avoid causal claims about loyalty or repeat purchase drivers.

## Deliverables

- Python data preparation and analysis script
- MySQL business analysis queries
- Cleaned dataset and data-quality outputs
- Power BI PBIX file
- Detailed project report and data dictionary
- Stakeholder presentation
- README and supporting charts



