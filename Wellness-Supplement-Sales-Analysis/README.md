# Wellness Supplement Sales Intelligence

**End-to-end analysis of 5+ years of weekly online supplement sales on Amazon, Walmart and iHerb across the USA, UK and Canada: Python for data quality, analysis and statistics, and Power BI for an interactive 5-page dashboard.**

![Python](https://img.shields.io/badge/Python-3.11-0F766E?logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-0D9488?logo=numpy&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-15803D?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-22C55E)
![SciPy](https://img.shields.io/badge/SciPy-5B21B6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F97316?logo=jupyter&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%7C%20Power%20Query-7C3AED)

**Quick links:** [Notebook](notebooks/Supplement_Sales_Analysis.ipynb) · [Power BI project](powerbi/) · [DAX measures](powerbi/DAX_Measures.md) · [Cleaned data](data/processed/supplement_sales_clean.csv) · [Raw data](data/raw/Supplement_Sales_Weekly_Expanded.csv)

![Executive Overview](images/dashboard_01_executive_overview.jpg)

## Project at a Glance

| Gross revenue | Net revenue | Units sold | Avg discount | Return rate | Avg weekly revenue |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **$22.91M** | **$20.07M** | **658K** | **12.4%** | **1.02%** | **$83.6K** |

**Headline finding:** discounts do **not** sell more units. Every discount band sells about 150 units per listing, yet $2.84M (12.4% of gross revenue) was given away. A 15% discount cap would have kept about **$0.45M** more net revenue.

---

## Table of Contents
1. [About the Project](#1-about-the-project)
2. [Dataset: Table of Data in Brief](#2-dataset-table-of-data-in-brief)
3. [Solution Architecture](#3-solution-architecture)
4. [Repository Structure](#4-repository-structure)
5. [Analysis Workflow (Jupyter Notebook)](#5-analysis-workflow-jupyter-notebook)
6. [Power BI Dashboard](#6-power-bi-dashboard)
7. [Key Insights](#7-key-insights)
8. [Recommendations](#8-recommendations)
9. [Conclusion](#9-conclusion)
10. [How to Run](#10-how-to-run)
11. [Skills Demonstrated](#11-skills-demonstrated)
12. [Limitations and Next Steps](#12-limitations-and-next-steps)

---

## 1. About the Project

### What
A complete analytics project on the weekly sales of **16 health and wellness supplements** in **10 categories** (vitamins, minerals, protein, omega-3, sleep aids, hydration and more), sold on **3 marketplaces** in **3 countries** from **January 2020 to March 2025**.

### Why
Wellness brands that sell through online marketplaces must decide where to spend their discount and marketing budget, which products to push and how to split stock between channels. Those decisions need facts, not assumptions, about what really drives revenue.

### How
1. **Audit** the raw data for quality and internal consistency (Pandas, NumPy).
2. **Clean and engineer features**: net revenue, discount amount, return rate, calendar fields, price and discount bands.
3. **Analyse and test**: trend, run-rate growth, seasonality, Pareto, CAGR, correlations, Kruskal-Wallis, chi-square and Pearson tests (Matplotlib, SciPy).
4. **Model** the cleaned data in Power BI as a star schema with a Power Query pipeline and 26 DAX measures.
5. **Visualise** the results in a 5-page interactive dashboard with a custom theme.

### Business questions and answers

| Business question | Answer | Dashboard page |
|---|---|---|
| Is revenue growing? | No. It is stable at about $83.6K per week. The run-rate fell 2.8% in 2024 and 5.9% in Q1 2025 | Executive Overview, Trends & Seasonality |
| Is there seasonality? | Mild: December (+4.8%) and June (+4.0%) peak; November (-4.8%) and April (-4.0%) dip | Trends & Seasonality |
| Which products and categories drive revenue? | Biotin leads ($1.49M), but every category earns about $1.4M per product. Category totals reflect assortment size | Product & Category |
| Which products are growing? | Fish Oil, Multivitamin and Iron are growing; Pre-Workout, Vitamin C and Creatine are declining | Notebook section 10.3 |
| Is one platform or country better? | No. Each holds 32-34% of revenue and the differences are not statistically significant | Platform & Country |
| Do discounts or lower prices sell more units? | No. Units per listing stay flat across all discount bands and price bands | Pricing, Discounts & Returns |
| Where are returns highest? | Returns are low overall (1.02%); Hydration is highest at 1.07% | Pricing, Discounts & Returns |

---

## 2. Dataset: Table of Data in Brief

**Source:** [Supplement Sales Data, Kaggle (zahidmughal2343)](https://www.kaggle.com/datasets/zahidmughal2343/supplement-sales-data), file `Supplement_Sales_Weekly_Expanded.csv`. An unchanged copy is stored in [`data/raw/`](data/raw/).

### At a glance

| Item | Value |
|---|---|
| Rows x columns | 4,384 x 10 |
| Grain | One row per product per week (16 products x 274 weeks) |
| Period | 6 Jan 2020 to 31 Mar 2025 (week starts on Monday) |
| Products / categories | 16 / 10 |
| Platforms | Amazon, Walmart, iHerb |
| Countries | USA, UK, Canada |
| Missing values / duplicates | 0 / 0 |

### Data dictionary

| Column | Type | Description | Example |
|---|---|---|---|
| `Date` | date | Week start date (Monday) | 2020-01-06 |
| `Product Name` | text | Supplement product | Whey Protein |
| `Category` | text | Product category | Protein |
| `Units Sold` | integer | Units sold in the week | 143 |
| `Price` | decimal | Unit list price (USD) | 31.98 |
| `Revenue` | decimal | Units Sold x Price, **before** discount | 4,573.14 |
| `Discount` | decimal | Discount rate (0 to 0.25) | 0.03 |
| `Units Returned` | integer | Units returned by customers | 2 |
| `Location` | text | Country | Canada |
| `Platform` | text | Marketplace | Walmart |

### Sample rows

| Date | Product Name | Category | Units Sold | Price | Revenue | Discount | Units Returned | Location | Platform |
|---|---|---|---:|---:|---:|---:|---:|---|---|
| 2020-01-06 | Whey Protein | Protein | 143 | 31.98 | 4,573.14 | 0.03 | 2 | Canada | Walmart |
| 2020-01-06 | Vitamin C | Vitamin | 139 | 42.51 | 5,908.89 | 0.04 | 0 | UK | Amazon |
| 2020-01-06 | Fish Oil | Omega | 161 | 12.91 | 2,078.51 | 0.25 | 0 | Canada | Amazon |
| 2020-01-06 | Multivitamin | Vitamin | 140 | 16.07 | 2,249.80 | 0.08 | 0 | Canada | Walmart |
| 2020-01-06 | Pre-Workout | Performance | 157 | 35.47 | 5,568.79 | 0.25 | 3 | Canada | iHerb |

### Products by category

| Category | Products |
|---|---|
| Vitamin | Biotin, Multivitamin, Vitamin C |
| Mineral | Iron Supplement, Magnesium, Zinc |
| Protein | Collagen Peptides, Whey Protein |
| Performance | Creatine, Pre-Workout |
| Omega | Fish Oil |
| Amino Acid | BCAA |
| Herbal | Ashwagandha |
| Sleep Aid | Melatonin |
| Fat Burner | Green Tea Extract |
| Hydration | Electrolyte Powder |

### Engineered columns (cleaned file used by Power BI)

| Column | Logic |
|---|---|
| `Gross Revenue` | Renamed from `Revenue`; the audit showed it is pre-discount (Units x Price matches 100% of rows) |
| `Discount Amount` | Gross Revenue x Discount Rate |
| `Net Revenue` | Gross Revenue - Discount Amount |
| `Country`, `Unit Price`, `Discount Rate` | Renamed from `Location`, `Price`, `Discount` |
| `Price Band` | $10-20, $20-30, $30-40, $40-50, $50-60 |
| `Discount Band` | 00-05%, 05-10%, 10-15%, 15-20%, 20-25% |

---

## 3. Solution Architecture

```mermaid
flowchart LR
    A["Kaggle CSV<br/>4,384 rows"] --> B["Jupyter notebook<br/>audit, cleaning, features"]
    B --> C["EDA and statistical tests<br/>NumPy, Pandas, Matplotlib, SciPy"]
    B --> D["supplement_sales_clean.csv"]
    D --> E["Power Query<br/>CsvSource parameter"]
    E --> F["Star schema<br/>26 DAX measures"]
    F --> G["5-page Power BI dashboard"]
```

---

## 4. Repository Structure

```
Wellness-Supplement-Sales-Analysis/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/Supplement_Sales_Weekly_Expanded.csv      # original Kaggle file
│   └── processed/
│       ├── supplement_sales_clean.csv                 # cleaned fact table (Power BI source)
│       ├── product_summary.csv
│       └── monthly_summary.csv
├── notebooks/
│   └── Supplement_Sales_Analysis.ipynb                # full analysis with saved outputs
├── powerbi/
│   ├── Supplement_Sales_Dashboard.pbip                # open this in Power BI Desktop
│   ├── Supplement_Sales_Dashboard.Report/             # pages, visuals, theme, backgrounds
│   ├── Supplement_Sales_Dashboard.SemanticModel/      # tables, relationships, Power Query, DAX
│   ├── DAX_Measures.md                                # every measure with its formula
│   ├── theme/WellnessTealOrangeTheme.json             # importable Power BI theme
│   └── backgrounds/                                   # page background designs
└── images/                                            # dashboard, notebook and palette images
```

---

## 5. Analysis Workflow (Jupyter Notebook)

[`notebooks/Supplement_Sales_Analysis.ipynb`](notebooks/Supplement_Sales_Analysis.ipynb) contains every step with its outputs saved, so it reads like a report directly on GitHub.

| # | Step | Techniques |
|---|---|---|
| 1-2 | Business context, setup, shared palette | Matplotlib styling, reusable helpers |
| 3-4 | Loading and data understanding | `info()`, data dictionary, cardinality, `describe()` |
| 5 | Data quality audit | Missing and duplicate checks, panel completeness, `np.isclose` revenue check, rule checks, IQR and z-score outliers, box plots |
| 6 | Cleaning and feature engineering | Renaming, typing, derived money columns, calendar fields, `pd.cut` bands, categorical dtypes, assertions |
| 7 | Headline KPIs | NumPy aggregates, gradient KPI tiles |
| 8 | Distributions | Histograms with mean, median and skewness |
| 9 | Time series | Weekly trend, 13-week rolling mean, `np.polyfit` trend, run-rate YoY, monthly resampling, year x month heatmap, seasonality index |
| 10 | Category and product | Normalised revenue per product, Pareto with `np.cumsum`, CAGR |
| 11 | Platform and country | Share donuts, platform x country matrix, Kruskal-Wallis, chi-square |
| 12 | Pricing and discounts | `np.corrcoef` matrix, discount bands with 95% CI, price-volume regression, discount-cap simulation |
| 13 | Returns | Return rate by category, platform and country |
| 14-17 | Validation, insights, export, conclusion | Test summary table, recommendations, reconciled CSV export |

### Selected notebook charts

![KPI tiles](images/notebook_kpi_tiles.png)
![Weekly revenue trend](images/notebook_weekly_trend.png)
![Seasonality](images/notebook_seasonality.png)
![Discount effectiveness](images/notebook_discount_effect.png)

---

## 6. Power BI Dashboard

> *The page images below are previews rendered from the report's layout and the same data. Open the `.pbip` file in Power BI Desktop for the live, interactive version.*

### Design system

![Colour palette](images/palette.png)

- **Theme:** a custom Power BI theme ([`WellnessTealOrangeTheme.json`](powerbi/theme/WellnessTealOrangeTheme.json)) built on the teal, orange, white, green and purple palette above.
- **Backgrounds:** a deep teal to deep purple gradient with soft orange, green and purple glows, a fine linen and grain texture, faint molecule, hexagon, capsule and leaf elements, a glass header and white rounded panels with drop shadows and gradient accent bars.
- **KPI cards:** gradient icon badges (coin, wallet, box, tag, return arrow, trend, trophy, cart and more).
- **Consistent colour meaning:** Amazon is orange, Walmart is teal and iHerb is green on every page; countries use shades of purple.

### Interactivity
- Four **synced dropdown slicers** (Year, Platform, Country, Category) on every page.
- **Cross-filtering:** click any bar, slice or cell to filter the rest of the page.
- An expandable **Category > Product** scorecard matrix and tooltips on every visual.
- KPI cards react to the slicers. For example, **Run-Rate YoY %** compares the selected year with the year before, or the latest full year when no year is selected.

### Data model

```mermaid
erDiagram
    CALENDAR ||--o{ SALES : "Date"
    PRODUCTS ||--o{ SALES : "Product"
    SALES {
        date Date FK
        string Product FK
        string Country
        string Platform
        int Qty_Sold
        float Unit_Price
        float Gross_Revenue_Amount
        float Discount_Rate
        float Discount_Value
        float Net_Revenue_Amount
        int Qty_Returned
        string Price_Band
        string Discount_Band
    }
    PRODUCTS {
        string Product PK
        string Category
    }
    CALENDAR {
        date Date PK
        int Year
        string Quarter
        string Month
        date Month_Start
        date Week_Start
    }
```

- **Power Query:** a `CsvSource` parameter (this repository's cleaned CSV on GitHub by default, or a local file path) feeds a staging query that sets types and renames columns. `Sales` and `Products` are built from it, and `Calendar` is generated in M.
- **DAX:** 26 measures in 5 display folders (Revenue, Volume, Time, Product, Channel). The full list is in [`DAX_Measures.md`](powerbi/DAX_Measures.md). Example:

```dax
Avg Weekly Revenue = DIVIDE ( [Gross Revenue], [Weeks in Period] )

Rolling 13W Avg Revenue =
VAR _end = MAX ( 'Calendar'[Date] )
VAR _window = DATESINPERIOD ( 'Calendar'[Date], _end, -91, DAY )
VAR _weeks = CALCULATE ( [Weeks in Period], _window )
VAR _revenue = CALCULATE ( [Gross Revenue], _window )
RETURN
    IF ( NOT ISBLANK ( [Gross Revenue] ) && _weeks = 13, DIVIDE ( _revenue, 13 ) )
```

### Dashboard pages

| Page | Visuals | Answers |
|---|---|---|
| 1. Executive Overview | 6 KPI cards, monthly gross vs net area chart, platform donut, category bars, country x platform stacked columns, yearly run-rate combo chart | How big is the business and is it growing? |
| 2. Trends & Seasonality | 4 KPI cards, weekly revenue with 13-week rolling average, year x month heatmap, seasonality index | When does demand peak? |
| 3. Product & Category | Top product card, Category > Product treemap, product ranking, scorecard matrix, revenue per product | What drives revenue? |
| 4. Platform & Country | Platform KPI cards, platform x country heatmap, yearly platform comparison, monthly platform trend, platform mix per country | Which channel performs best? |
| 5. Pricing, Discounts & Returns | Discount and price KPIs, units by price band, gross vs net by year, return rate by category, price vs volume scatter, discount cost vs units | Do discounts pay off? |

#### Page 1: Executive Overview
![Executive Overview](images/dashboard_01_executive_overview.jpg)

#### Page 2: Trends & Seasonality
![Trends & Seasonality](images/dashboard_02_trends_seasonality.jpg)

#### Page 3: Product & Category
![Product & Category](images/dashboard_03_product_category.jpg)

#### Page 4: Platform & Country
![Platform & Country](images/dashboard_04_platform_country.jpg)

#### Page 5: Pricing, Discounts & Returns
![Pricing, Discounts & Returns](images/dashboard_05_pricing_discounts_returns.jpg)

---

## 7. Key Insights

| # | Insight | Evidence |
|---|---|---|
| 1 | **Revenue is stable but not growing** | About $83.6K per week; trend slope +$1.9/week, not significant (p = 0.78) |
| 2 | **Momentum softened recently** | Run-rate: 2023 +2.2%, 2024 -2.8%, Q1 2025 -5.9% |
| 3 | **Mild but real seasonality** | Dec +4.8%, Jun +4.0%, Feb +3.3% vs Nov -4.8%, Apr -4.0%, Jan -3.8% (Kruskal-Wallis p = 0.016) |
| 4 | **Discounts do not sell more units** | About 150 units per listing in every discount band (p = 0.54); discount vs units r = -0.01 |
| 5 | **Demand is price-insensitive** | Price vs units r = 0.01 across the $10-60 range |
| 6 | **$2.84M (12.4% of gross) was given away in discounts** | Gross $22.91M vs net $20.07M |
| 7 | **Category totals reflect assortment size, not demand** | Every category earns $1.40M-$1.46M per product; Vitamin and Mineral lead only because they have 3 products each |
| 8 | **No dependency on a hero product** | Top 5 products = 32.1% of revenue; 13 of 16 products are needed to reach 80% |
| 9 | **Growth and decline pockets** | CAGR 2020-24: Fish Oil +2.7%, Multivitamin +2.4%, Iron +2.2% vs Pre-Workout -4.6%, Vitamin C -3.7%, Creatine -2.4% |
| 10 | **Balanced channels and countries** | iHerb 34.3%, Amazon 33.5%, Walmart 32.2%; Canada 34.3%, UK 33.6%, USA 32.1%; differences not significant (p > 0.3) |
| 11 | **Returns are low** | 1.02% of units; highest in Hydration (1.07%), lowest in Herbal (0.95%) |

---

## 8. Recommendations

| Priority | Action | Expected impact |
|---|---|---|
| 1 | **Cap discounts at 10-15%** and replace blanket discounts with targeted, A/B-tested promotions | +$0.45M (+2.2%) net revenue with a 15% cap, +$1.01M (+5.0%) with a 10% cap, assuming volumes stay flat as the data shows |
| 2 | **Test small price increases** on top sellers (Biotin, Zinc, Fish Oil) | Higher revenue per unit, because demand shows no price sensitivity |
| 3 | **Grow through assortment:** add products to growing lines (Omega, Fat Burner, Hydration) and review the shrinking Performance range | New revenue streams; each product earns about $1.4M over the period |
| 4 | **Plan for seasonality:** build stock and campaigns for the June and December peaks, and promote in November, January and April | Fewer stock-outs at peaks, steadier weekly revenue |
| 5 | **Keep the multi-channel strategy** and rebalance channel budgets yearly | Low channel risk; budgets follow the platform that leads each year |
| 6 | **Track the 2024-25 slowdown** with the Run-Rate YoY KPI | Early warning before the decline grows |

---

## 9. Conclusion

Over 274 weeks the business generated **$22.91M gross and $20.07M net revenue** from **658K units**. Sales are remarkably **stable and evenly spread** across products, categories, platforms and countries. That makes the business resilient, but it is **not growing**, and the run-rate weakened in 2024 and Q1 2025.

The most valuable finding is about **pricing**: neither discounts nor lower prices sell more units, yet 12.4% of gross revenue is discounted away. A disciplined discount policy is the fastest lever for profit. Growth has to come from **assortment expansion** in the rising categories and from **seasonal planning** around the June and December peaks.

---

## 10. How to Run

### Python notebook
```bash
git clone https://github.com/VENOMDANGER2004/Projects.git
cd Projects/Wellness-Supplement-Sales-Analysis
pip install -r requirements.txt
cd notebooks
jupyter lab Supplement_Sales_Analysis.ipynb
```
Running all cells re-creates the files in `data/processed/`.

### Power BI dashboard
1. Install **Power BI Desktop** (Windows).
2. Get the files: clone the repository as above, or on GitHub click **Code > Download ZIP** and extract it.
3. Open `Wellness-Supplement-Sales-Analysis/powerbi/Supplement_Sales_Dashboard.pbip`. If Power BI asks, enable *File > Options and settings > Options > Preview features > Power BI Project (.pbip) save option* and open the file again.
4. Click **Home > Refresh**. The data loads from this repository's cleaned CSV on GitHub; choose **Anonymous** if Power BI asks how to connect.
5. To work offline instead, go to *Home > Transform data > Edit parameters* and set `CsvSource` to the full local path of `data/processed/supplement_sales_clean.csv`.
6. To get a single-file copy, use **File > Save as** and choose the `.pbix` file type.

The theme (`powerbi/theme/`) and page backgrounds (`powerbi/backgrounds/`) are also provided separately, in case you want to restyle or rebuild a page.

---

## 11. Skills Demonstrated

- **Data quality:** completeness and consistency checks, rule validation, outlier screening
- **Data wrangling:** Pandas cleaning, feature engineering, categorical optimisation, reconciled exports
- **Analytics and statistics:** run-rate normalisation, seasonality index, Pareto, CAGR, Kruskal-Wallis, chi-square, Pearson correlation, what-if simulation
- **Visualisation:** a consistent Matplotlib style system and a custom Power BI theme with designed page backgrounds
- **BI modelling:** star schema, parameterised Power Query, date table, 26 DAX measures including time intelligence
- **Business communication:** questions mapped to answers, insights tied to evidence, prioritised recommendations

---

## 12. Limitations and Next Steps

- The near-uniform price and discount distributions, the even platform and country split and the absence of any price-volume relationship suggest the Kaggle dataset is **simulated**. The workflow transfers directly to real sales data, but the effect sizes should not be read as real market behaviour.
- The data has no cost information, so profit and margin cannot be measured directly.
- **Next steps:** weekly revenue forecasting (SARIMA or Prophet), price-elasticity modelling on real transaction data, and A/B testing of the discount cap.

---

**Author:** Vaibhav Sharma, B.E. Electronics & Communication Engineering (CS Minor), Thapar Institute of Engineering and Technology
