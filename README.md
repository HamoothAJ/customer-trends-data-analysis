# Customer Shopping Behavior Analysis

An end-to-end retail data analytics project using **Python, PostgreSQL, and Power BI** to transform customer shopping data into actionable business insights.

## Project Overview

This project analyzes 3,900 retail purchases to understand customer spending patterns, product preferences, discount usage, subscription behavior, and customer loyalty. It combines data preparation, SQL-based business analysis, and interactive visualization to support informed marketing and product decisions.

## Business Problem

A retail company wants to improve sales, customer satisfaction, and long-term loyalty by understanding purchasing patterns across customer demographics and product categories.

**Business question:** How can customer shopping data be used to identify trends, improve engagement, and optimize marketing and product strategies?

## Technologies Used

| Technology | Purpose |
| --- | --- |
| Python | Data preparation and exploratory data analysis (EDA) |
| pandas | Data cleaning, transformation, and feature engineering |
| PostgreSQL | Structured data storage and database analysis |
| SQL | Business queries, aggregation, ranking, and customer segmentation |
| Power BI | Interactive dashboards and data visualization |
| PowerPoint | Communication of findings and recommendations |

## Dataset Overview

| Attribute | Value |
| --- | ---: |
| Purchase records | 3,900 |
| Original columns | 18 |
| Missing review ratings | 37 |
| Product categories | 4 |

The dataset includes customer demographics (age, gender, location, subscription status), purchase details (item, category, purchase amount in USD, season, size, color), and shopping behavior (discount usage, promo codes, previous purchases, purchase frequency, review ratings, and shipping preferences).

Product categories: Clothing, Accessories, Footwear, and Outerwear.

## Project Workflow

```mermaid
flowchart LR
    A[Raw shopping data] --> B[Python and pandas: cleaning and EDA]
    B --> C[PostgreSQL: cleaned data]
    C --> D[SQL: business analysis]
    D --> E[Power BI: dashboard]
    E --> F[Business recommendations]
```

### 1. Data Preparation and Exploratory Data Analysis

- Loaded the dataset using pandas.
- Examined data structure and summary statistics using `df.info()` and `df.describe()`.
- Identified 37 missing review ratings and imputed them using the median rating of the corresponding product category.
- Standardized column names to snake_case.
- Created `age_group` by grouping customer ages.
- Created `purchase_frequency_days` from purchase frequency information.
- Checked redundancy between `discount_applied` and `promo_code_used` and removed `promo_code_used`.
- Loaded the cleaned DataFrame into PostgreSQL for further analysis.

### 2. SQL Business Analysis

Ten business questions were investigated using PostgreSQL:

| No. | Analysis | Business purpose |
| --- | --- | --- |
| 1 | Revenue by gender | Compare revenue contributions across genders |
| 2 | High-spending discount users | Identify discount users who spend above average |
| 3 | Top five products by rating | Identify products with the highest average review ratings |
| 4 | Shipping type comparison | Compare average spending for Standard and Express shipping |
| 5 | Subscribers vs. non-subscribers | Compare customer counts, average spending, and revenue |
| 6 | Discount-dependent products | Identify products with the largest share of discounted purchases |
| 7 | Customer segmentation | Classify customers as New, Returning, or Loyal based on purchase history |
| 8 | Top products per category | Rank the most frequently purchased products in each category |
| 9 | Repeat buyers and subscriptions | Examine subscription status among customers with more than five previous purchases |
| 10 | Revenue by age group | Identify age groups contributing the most revenue |

### 3. Power BI Dashboard

The interactive Customer Behavior Dashboard presents the following indicators:

- Number of customers: **3,900**
- Average purchase amount: **$59.76**
- Average review rating: **3.75/5**
- Subscription distribution: **27% subscribed, 73% not subscribed**
- Revenue and sales by product category
- Revenue and sales by age group

Dashboard filters include subscription status, gender, product category, and shipping type, allowing stakeholders to explore specific customer segments.

## Key Findings

### Revenue and Customer Spending

| Metric | Result |
| --- | ---: |
| Total revenue | $233,081 |
| Male customer revenue | $157,890 |
| Female customer revenue | $75,191 |
| High-spending discount users | 839 |
| Average Express shipping purchase | $60.48 |
| Average Standard shipping purchase | $58.46 |

Male customers contribute more total revenue in the dataset. Express shipping customers spend approximately 3.5% more per purchase than Standard shipping customers. These descriptive results do not establish causation.

### Subscription Analysis

| Subscription status | Customers | Average spend | Total revenue |
| --- | ---: | ---: | ---: |
| Subscribed | 1,053 | $59.49 | $62,645 |
| Not subscribed | 2,847 | $59.87 | $170,436 |

Most customers are not subscribed, presenting an opportunity to improve subscription adoption. Average purchase amounts are similar across the two groups.

Among customers with more than five previous purchases, 958 are subscribers and 2,518 are non-subscribers. The counts alone do not establish whether repeat buyers are more likely to subscribe.

### Customer Segmentation

| Segment | Customers |
| --- | ---: |
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

The Loyal segment represents approximately 79.9% of the dataset, highlighting the importance of retaining existing customers.

### Top Five Rated Products

| Product | Average rating |
| --- | ---: |
| Gloves | 3.86 |
| Sandals | 3.84 |
| Boots | 3.82 |
| Hat | 3.80 |
| Skirt | 3.78 |

### Products with the Highest Discount Usage

| Product | Share of discounted purchases |
| --- | ---: |
| Hat | 50.00% |
| Sneakers | 49.66% |
| Coat | 49.07% |
| Sweater | 48.17% |
| Pants | 47.37% |

### Revenue by Age Group

| Age group | Revenue |
| --- | ---: |
| Young Adult | $62,143 |
| Middle-aged | $59,197 |
| Adult | $55,978 |
| Senior | $55,763 |

Young Adults contribute the highest total revenue. Clothing leads the dashboard's category revenue and sales charts.

## Business Recommendations

- **Boost subscriptions:** Introduce exclusive subscriber benefits and targeted subscription promotions.
- **Strengthen loyalty programs:** Reward repeat purchases and encourage New and Returning customers to become Loyal customers.
- **Optimize discount policies:** Monitor discount usage and balance promotional sales with profit margins.
- **Improve product positioning:** Promote highly rated and best-selling products in marketing campaigns.
- **Target customer segments:** Focus campaigns on high-revenue age groups and evaluate tailored offers for Express shipping users.

## How to Reproduce the Analysis

1. Obtain the original shopping behavior dataset and the project's Python, SQL, and Power BI files.
2. Open the Python analysis in a suitable Python environment and install the dependencies required by the actual script or notebook.
3. Run the data cleaning and feature engineering steps.
4. Configure a PostgreSQL database connection and load the cleaned data.
5. Execute the SQL business queries against the imported table.
6. Open the Power BI report, configure its data source, and refresh the dashboard.

Keep database credentials outside committed source code. Exact dependency versions, database connection settings, and executable filenames were not specified in the supplied documentation.

## Suggested Repository Structure

```text
customer-shopping-behavior-analysis/
├── README.md
├── data/          # Dataset, if permitted to redistribute
├── python/        # Python scripts or notebooks
├── sql/           # Business analysis queries
├── dashboard/     # Power BI report and dashboard screenshots
└── docs/          # Business problem, analysis report, and presentation
```

This is a suggested organization; adapt it to the actual repository contents.

## Project Documentation

- `Business Problem  Document.pdf` — Business context, objectives, and deliverables.
- `Customer Shopping Behavior Analysis.pdf` — Data preparation, SQL results, dashboard, and recommendations.
- `Customer-Shopping-Behavior-Analysis.pptx` — Stakeholder presentation.

## Data Validation and Limitations

The numerical findings above use the SQL output tables and dashboard in the analysis report (pages 3–7) as the reference. The presentation contains conflicting figures for gender revenue, product ratings, shipping expenditure, subscription metrics, and customer segmentation (slides 4, 6–9). These should be reconciled with the original dataset before the presentation is published. The underlying dataset, executable code, and Power BI project file were not available for independent verification when preparing this README.

The findings are descriptive rather than causal. The business problem mentions sales channels, seasonal patterns, and payment preferences, but the supplied SQL results do not establish specific findings for those topics.

## Conclusion

This project demonstrates an end-to-end data analytics workflow covering data cleaning, feature engineering, relational database integration, SQL business analysis, customer segmentation, dashboard development, and business reporting. The results provide a foundation for improving customer engagement, retention, product positioning, and marketing strategies.
