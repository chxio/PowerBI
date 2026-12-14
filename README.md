# Sales dashboard in Power BI

An interactive Power BI dashboard that analyses a year (2018) of e-commerce orders across Indian states: revenue, profit, quantity, product categories and payment modes.

## What's inside

| File | Purpose |
| --- | --- |
| [`NY SALES DB.pbix`](NY%20SALES%20DB.pbix) | The Power BI report |
| [`Orders.csv`](Orders.csv) | Order header: order ID, date, customer, state and city |
| [`Details.csv`](Details.csv) | Order lines: amount, profit, quantity, category, sub-category and payment mode |
| [`dark-gradient.jpg`](dark-gradient.jpg) | Report background |

## Data model

The two tables join on **Order ID**. `Orders` gives the where and when; `Details` gives the what and how much. This supports questions such as:

- Which states and cities drive the most revenue and profit?
- Which categories and sub-categories sell the most, and which are profitable?
- How do customers pay (COD, UPI, EMI, cards), and how does that vary by region?
- How do sales trend month by month?

## Open it

1. Install [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (Windows).
2. Open `NY SALES DB.pbix`. If prompted, point the data source to the two CSV files in this folder.

**Tech:** Power BI, DAX, Power Query
