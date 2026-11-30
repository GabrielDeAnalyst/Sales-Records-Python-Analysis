# 📦 Sales Records Analysis with Python

> A pandas analysis of 10,000 sales orders that reproduces the Sales-Revenue-Analysis Power BI dashboard and extends it with profit, regional, time and shipping analysis.

![Python](https://img.shields.io/badge/Python-pandas-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

---

## 📖 Table of Contents

- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Dataset Information](#-dataset-information)
- [Tools and Technologies](#-tools-and-technologies)
- [Data Cleaning Process](#-data-cleaning-process)
- [Dashboard Reproduction](#-dashboard-reproduction)
- [Analysis Results](#-analysis-results)
- [Key Insights](#-key-insights)
- [Business Recommendations](#-business-recommendations)
- [Limitations](#-limitations)
- [Next Steps](#-next-steps)
- [How to Run](#-how-to-run)
- [Project Files](#-project-files)
- [Author](#-author)

---

## 📌 Project Overview

This project is the Python counterpart of the Power BI project [Sales-Revenue-Analysis-Dashboard](https://github.com/GabrielDeAnalyst/Sales-Revenue-Analysis-Dashboard). It uses the same data and shows that the Python results match the dashboard figures. It then adds analysis that the dashboard does not cover: profit margin by item type, revenue per country by region, yearly revenue and shipping time by order priority.

**Key metrics:**

| Metric | Value |
|---|---|
| Total Revenue | $13.33bn |
| Total Cost | $9.38bn |
| Total Profit | $3.95bn |
| Profit Margin | 29.6% |
| Units Sold | 50.03M |

![Revenue by item type](images/revenue-by-item-type.png)

---

## ❓ Business Questions

1. What are total revenue, cost, profit and units sold?
2. Which countries generate the most revenue?
3. How is revenue distributed across item types, order priorities, regions and sales channels?
4. Which item types generate the most profit, and at what margin?
5. How has revenue changed over time?
6. How long do orders take to ship, and does it depend on the order priority?

---

## 💾 Dataset Information

**Source:** the Sales Records dataset used in the Power BI project [Sales-Revenue-Analysis-Dashboard](https://github.com/GabrielDeAnalyst/Sales-Revenue-Analysis-Dashboard).

**Size:** 10,000 orders and 14 columns, from 01 January 2010 to 28 July 2017, covering 185 countries, 7 regions and 12 item types.

**Columns:** Region, Country, Item Type, Sales Channel, Order Priority, Order Date, Order ID, Ship Date, Units Sold, Unit Price, Unit Cost, Total Revenue, Total Cost, Total Profit.

---

## 🔧 Tools and Technologies

- Python 3
- pandas (data analysis)
- Matplotlib (charts)
- Jupyter Notebook
- GitHub

---

## 🧹 Data Cleaning Process

The data needs little cleaning. The notebook performs four steps:

1. **Missing values and duplicates:** none found (0 missing values, 0 duplicate rows, 0 duplicate Order IDs).
2. **Date columns:** Order Date and Ship Date are converted from text to dates.
3. **Consistency checks:** Total Revenue, Total Cost and Total Profit agree with units, unit price and unit cost, and no order ships before it is placed.
4. **New columns:** Year, Ship Delay (days), Profit Margin and a readable Priority label (C = Critical, H = High, M = Medium, L = Low, an assumption based on the usual meaning of the codes).

---

## 🔁 Dashboard Reproduction

The notebook rebuilds the six dashboard cards and the six dashboard charts in the same order. The table compares the dashboard with the Python output.

| Dashboard visual | Power BI | Python |
|---|---|---|
| Total Revenue | $13.33bn | $13.33bn |
| Total Cost | $9.38bn | $9.38bn |
| Total Profit | $3.95bn | $3.95bn |
| Units Sold | 50.03M | 50.03M |
| Unit Cost (sum) | $1.89M | $1.89M |
| Unit Price (sum) | $2.68M | $2.68M |
| Revenue by Item Type: Household | $2.90bn (21.74%) | $2.90bn (21.74%) |
| Revenue by Region: Europe | $3.5bn | $3.5bn |
| Revenue by Sales Channel: Offline | $6.68bn (50.07%) | $6.68bn (50.07%) |
| Revenue by Sales Channel: Online | $6.66bn (49.93%) | $6.66bn (49.93%) |
| Top country: Taiwan | $113.11M | $113.11M |
| Countries above $90M | 18 | 18 |

Power BI has dedicated map and treemap visuals. In Python, the country map is shown as a bar chart of the top 10 countries, and the treemap of countries above $90M is shown as a bar chart of the same countries. The Unit Cost and Unit Price cards add up the values of all orders. They are reproduced so that the outputs match.

---

## 📊 Analysis Results

**Profit margin by item type**

![Profit margin by item type](images/profit-margin-by-item-type.png)

**Revenue by region**

![Revenue by region](images/revenue-by-region.png)

**Revenue by year**

![Revenue by year](images/revenue-by-year.png)

**Shipping time by order priority**

![Shipping time by order priority](images/shipping-time-by-priority.png)

---

## 🔍 Key Insights

- **The Python results match the Power BI dashboard.** Total revenue is $13.33bn, total cost $9.38bn, total profit $3.95bn and units sold 50.03M, an overall profit margin of 29.6%.
- **Household generates the most revenue and profit.** It contributes 21.74% of revenue and $719M of profit. Cosmetics follows closely in profit ($713M) on only 13.45% of revenue, because its profit margin is higher (39.8% against 24.8%).
- **Meat and Office Supplies contribute more to revenue than to profit.** Together they account for 32.7% of revenue but 18.9% of profit, with profit margins of 13.6% and 19.4%.
- **Clothes has the highest profit margin (67.2%) but only 3.6% of revenue.**
- **The overall profit margin depends only on the product mix.** Each item type has a single unit price and unit cost, so its margin is fixed.
- **Regional revenue reflects the number of countries in each region.** Europe and Sub-Saharan Africa have the highest revenue and the most countries (48 each). Revenue per country is similar across regions, between $70M and $84M.
- **Revenue is spread across 185 countries.** The ten largest countries account for 7.5% of revenue, and 18 countries exceed $90M, led by Taiwan ($113.11M).
- **Yearly revenue shows no clear trend.** Between 2010 and 2016 it ranged from $1.59bn to $1.87bn. The 2017 figure covers January to July only.
- **Sales channels and order priorities are almost evenly balanced.** Offline accounts for 50.07% of revenue and online for 49.93%, with similar profit margins (29.7% and 29.6%). Priorities C, L and H each bring in about $3.4bn, and M brings in $3.2bn.
- **Shipping time is similar for every order priority.** The average is 25.1 days, and each priority averages between 24.9 and 25.3 days. 39.5% of orders ship after more than 30 days.

---

## 💡 Business Recommendations

- **Report profit alongside revenue.** The dashboard ranks products, regions and countries by revenue only. Adding profit and margin would show which sales create the most value.
- **Expand the high-margin product lines.** The highest profit margins are Clothes (67%), Cereal (43%), Vegetables (41%), Cosmetics (40%).
- **Review pricing and costs for Meat and Office Supplies.** They generate $4.36bn of revenue at margins of 13.6% and 19.4%. A five-point improvement in their margin would add about $218M of profit.
- **Define shipping targets by order priority.** Shipping time is similar for every priority, and 40% of orders ship after more than 30 days. Faster shipping for Critical and High priority orders would give the priority levels a practical meaning.
- **Compare regions on revenue per country and margin.** Total revenue by region mainly reflects the number of countries in each region.
- **Maintain both sales channels.** Online and offline sales are almost equal in revenue and margin, so the data gives no reason to favour one channel.

---

## 🚧 Limitations

- The dataset is a sample dataset with very uniform patterns. Orders are split almost evenly between the two sales channels and across the four order priorities, each item type has a single unit price and unit cost, and shipping times are similar for every group. The findings describe this dataset and should be validated on operational data before they are applied to a business.
- 2017 contains orders from January to July only, so the yearly comparison is limited to 2010 to 2016.
- The data is at order level. It has no customer, discount or return information, so questions on those topics cannot be answered.
- The Power BI map and treemap are reproduced as bar charts.

---

## 🚀 Next Steps

- Add a profit and margin page to the Power BI report.
- Test the effect of price and cost changes on the low-margin item types.
- Repeat the analysis in SQL to compare the three approaches (Power BI, Python and SQL).
- Apply the same workflow to a dataset with customer and discount information.

---

## 💻 How to Run

1. Install Python, then run `pip install -r requirements.txt`.
2. Start Jupyter with `jupyter notebook` and open `sales_records_analysis.ipynb`.
3. Select **Run → Run All Cells**.

The notebook reads `data/SalesRecords.csv` and saves its charts to the `images` folder.

---

## 📁 Project Files

```
Sales-Records-Python-Analysis
│
├── data
│   └── SalesRecords.csv
│
├── images
│   └── (charts saved by the notebook)
│
├── sales_records_analysis.ipynb
├── requirements.txt
└── README.md
```

---

## 👤 Author

### Olaogun Gabriel Olatunji

**Role:** Data Analyst | Python and Power BI

**Responsibilities:**

- Data cleaning and analysis with pandas
- Data visualization
- Business insights and recommendations

[GitHub](https://github.com/GabrielDeAnalyst)
