# Wellness Supplement Sales Intelligence

End-to-end sales analysis of **5+ years of weekly online supplement sales** (Amazon, Walmart and iHerb across the USA, UK and Canada), built with **Python (NumPy, Pandas, Matplotlib, SciPy)** and an interactive **Power BI** dashboard.

**Tech stack:** Python 3.11 · NumPy · Pandas · Matplotlib · SciPy · Jupyter · Power BI (Power Query, DAX, PBIP project format)

![Executive Overview](images/dashboard_01_executive_overview.jpg)

---

## Table of Contents
1. [About the Project: What, Why, How](#about-the-project-what-why-how)
2. [Dataset](#dataset)
3. [Repository Structure](#repository-structure)
4. [Analysis Workflow (Jupyter Notebook)](#analysis-workflow-jupyter-notebook)
5. [Power BI Dashboard](#power-bi-dashboard)
6. [Key Insights](#key-insights)
7. [Recommendations](#recommendations)
8. [Conclusion](#conclusion)
9. [How to Run](#how-to-run)
10. [Limitations and Next Steps](#limitations-and-next-steps)

---

## About the Project: What, Why, How

### What
A complete analytics project on the weekly sales of **16 health and wellness supplements** in **10 categories** (vitamins, minerals, protein, omega-3, sleep aids, hydration and more), sold on **3 marketplaces** in **3 countries** between **January 2020 and March 2025**.

### Why
Wellness brands that sell through online marketplaces need clear answers to everyday commercial questions:
- Is revenue growing, and is there seasonality to plan stock and campaigns around?
- Which products and categories really drive revenue, and which are growing or declining?
- Is one platform or country clearly better than the others?
- **Do discounts and lower prices actually sell more units, or do they just give margin away?**
- Where are product returns highest?

### How
1. **Data quality audit** with Pandas and NumPy: missing values, duplicates, panel completeness, revenue consistency, valid ranges, IQR and z-score outliers.
2. **Cleaning and feature engineering**: business-friendly names, net revenue, discount amount, return rate, calendar fields, price and discount bands.
3. **Exploratory and statistical analysis** in a Jupyter notebook: trend, run-rate growth, seasonality, Pareto, CAGR, correlations, Kruskal-Wallis, chi-square and Pearson tests.
4. **Power BI semantic model**: star schema, a Power Query pipeline from the cleaned CSV and 26 DAX measures.
5. **Five-page interactive Power BI dashboard** with a custom teal, orange, white, green and purple theme, gradient textured backgrounds and icon elements.

---

## Dataset

**Source:** [Supplement Sales Data, Kaggle (zahidmughal2343)](https://www.kaggle.com/datasets/zahidmughal2343/supplement-sales-data), file `Supplement_Sales_Weekly_Expanded.csv`. A copy is stored unchanged in [`data/raw/`](data/raw/).

### Dataset at a glance

| Item | Value |
|---|---|
| Rows x columns | 4,384 x 10 |
| Grain | One row per product per week (16 products x 274 weeks) |
| Period | 6 Jan 2020 to 31 Mar 2025 (every Monday) |
| Products / categories | 16 / 10 |
| Platforms | Amazon, Walmart, iHerb |
| Countries | USA, UK, Canada |
| Missing values / duplicates | 0 / 0 |
| Gross revenue | $22.91M |
| Units sold | 658,478 |

### Data dictionary (raw file)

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

### Engineered columns (cleaned file used by Power BI)

| Column | Logic |
|---|---|
| `Gross Revenue` | Renamed from `Revenue` (the audit proved it is pre-discount) |
| `Discount Amount` | Gross Revenue x Discount Rate |
| `Net Revenue` | Gross Revenue - Discount Amount |
| `Country`, `Unit Price`, `Discount Rate` | Renamed from `Location`, `Price`, `Discount` |
| `Price Band` | $10-20, $20-30, $30-40, $40-50, $50-60 |
| `Discount Band` | 00-05%, 05-10%, 10-15%, 15-20%, 20-25% |

---

## Repository Structure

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
│   └── Supplement_Sales_Analysis.ipynb                # full analysis with outputs
├── powerbi/
│   ├── Supplement_Sales_Dashboard.pbip                # open this in Power BI Desktop
│   ├── Supplement_Sales_Dashboard.Report/             # report pages, visuals, theme, backgrounds
│   ├── Supplement_Sales_Dashboard.SemanticModel/      # tables, relationships, Power Query, DAX
│   ├── DAX_Measures.md                                # every measure with explanation
│   ├── theme/WellnessTealOrangeTheme.json             # importable Power BI theme
│   └── backgrounds/                                   # page background designs
└── images/                                            # dashboard and notebook images
```

---

## Analysis Workflow (Jupyter Notebook)

[`notebooks/Supplement_Sales_Analysis.ipynb`](notebooks/Supplement_Sales_Analysis.ipynb) walks through every professional step, with all outputs saved:

| # | Step | Techniques |
|---|---|---|
| 1-2 | Business context, setup, shared colour palette | Matplotlib styling, reusable helpers |
| 3-4 | Loading and data understanding | `info()`, data dictionary, cardinality, `describe()` |
| 5 | Data quality audit | Missing and duplicate checks, panel completeness, `np.isclose` revenue check, rule checks, IQR and z-score outliers, box plots |
| 6 | Cleaning and feature engineering | Renaming, typing, derived money columns, calendar fields, `pd.cut` bands, categorical dtypes (memory reduced), assertions |
| 7 | Headline KPIs | NumPy aggregates, gradient KPI tiles |
| 8 | Distributions | Histograms with mean, median and skewness |
| 9 | Time series | Weekly trend + 13-week rolling mean, `np.polyfit` trend, run-rate YoY, monthly resampling, year x month heatmap, seasonality index |
| 10 | Category and product | Normalised revenue per product, Pareto with `np.cumsum`, CAGR |
| 11 | Platform and country | Share donuts, platform x country matrix, Kruskal-Wallis, chi-square |
| 12 | Pricing and discounts | `np.corrcoef` matrix, discount bands with 95% CI, price-volume regression, discount-cap simulation |
| 13 | Returns | Return rate by category, platform and country |
| 14-17 | Validation, insights, export, conclusion | Test summary table, recommendations, reconciled CSV export |

<p align="center">
  <img src="images/notebook_kpi_tiles.png" width="95%" alt="KPI tiles"><br>
  <img src="images/notebook_weekly_trend.png" width="95%" alt="Weekly trend"><br>
  <img src="images/notebook_seasonality.png" width="95%" alt="Seasonality"><br>
  <img src="images/notebook_discount_effect.png" width="95%" alt="Discount effectiveness">
</p>

---

## Power BI Dashboard

> *The images below are previews rendered from the report's layout and the same data. Open the `.pbip` file in Power BI Desktop for the live, interactive version.*

### Design
- **Colour palette:** teal `#0D9488`, orange `#F97316`, white `#FFFFFF`, greens `#15803D` / `#22C55E` / `#84CC16` and purples `#5B21B6` / `#7C3AED` / `#C4B5FD`, applied through a custom theme (`theme/WellnessTealOrangeTheme.json`).
- **Backgrounds:** a diagonal deep teal to deep purple gradient with soft orange, green and purple glows, a fine linen and grain texture, faint molecule, hexagon, capsule and leaf elements, a glass header and white rounded panels with drop shadows and gradient accent bars.
- **KPI cards:** gradient icon badges (coin, wallet, box, tag, return arrow, trend, trophy, cart and more) built into the page backgrounds.
- **Consistent colour meaning:** Amazon is orange, Walmart is teal and iHerb is green on every page; countries use shades of purple.

### Interactivity
- Four **synced dropdown slicers** (Year, Platform, Country, Category) on every page.
- **Cross-filtering** between all visuals: click a bar, slice or cell to filter the rest of the page.
- An expandable Category > Product scorecard matrix and default tooltips on every visual.

### Data model (star schema)

```
            Calendar (Date, Year, Quarter, Month, Month Start, Week Start)
                 │ 1
                 │
                 * 
Products ─1───*  Sales  (fact: units, prices, gross/net revenue, discounts, returns,
(Product,        │         platform, country, price band, discount band)
 Category)       └── 26 DAX measures
```

- **Power Query:** a `CsvSource` parameter (a GitHub raw URL by default, or a local file path) feeds a staging query that types and renames the columns. `Sales` and `Products` are built from it, and `Calendar` is generated in M.
- **Key DAX measures:** Gross and Net Revenue, Avg Discount %, Return Rate %, Avg Weekly Revenue (run-rate), Run-Rate YoY % (defaults to the latest full year), Rolling 13W Avg Revenue, Seasonality vs Avg %, Top Product, Top 5 Product Share %, Leading Platform. See [`powerbi/DAX_Measures.md`](powerbi/DAX_Measures.md).

### Page 1: Executive Overview
KPIs, monthly gross vs net revenue, platform share, category revenue, country by platform, and yearly run-rate with YoY growth.

![Executive Overview](images/dashboard_01_executive_overview.jpg)

### Page 2: Trends & Seasonality
Weekly revenue with a 13-week rolling average, a year x month heatmap and the seasonality index.

![Trends & Seasonality](images/dashboard_02_trends_seasonality.jpg)

### Page 3: Product & Category
Top product, a Category > Product treemap, product ranking, an expandable scorecard matrix and revenue per product.

![Product & Category](images/dashboard_03_product_category.jpg)

### Page 4: Platform & Country
Platform KPIs, a platform x country heatmap matrix, yearly platform comparison, monthly platform trend and platform mix per country.

![Platform & Country](images/dashboard_04_platform_country.jpg)

### Page 5: Pricing, Discounts & Returns
Discount and price KPIs, units by price band, gross vs net by year, return rate by category, price vs volume scatter and discount cost vs units by discount band.

![Pricing, Discounts & Returns](images/dashboard_05_pricing_discounts_returns.jpg)

---

## Key Insights

| # | Insight | Evidence |
|---|---|---|
| 1 | **Revenue is stable but not growing** | About $83.6K per week; trend slope +$1.9/week, not significant (p = 0.78) |
| 2 | **Momentum softened recently** | Run-rate: 2023 +2.2%, 2024 -2.8%, Q1 2025 -5.9% |
| 3 | **Mild but real seasonality** | Dec +4.8%, Jun +4.0%, Feb +3.3% vs Nov -4.8%, Apr -4.0%, Jan -3.8% (Kruskal-Wallis p = 0.016) |
| 4 | **Discounts do not sell more units** | ~150 units per listing in every discount band (p = 0.54); discount vs units r = -0.01 |
| 5 | **Demand is price-insensitive** | Price vs units r = 0.01 across the $10-60 range |
| 6 | **$2.84M (12.4% of gross) was given away in discounts** | Gross $22.91M vs net $20.07M |
| 7 | **Category totals reflect assortment size, not demand** | Every category earns $1.40M-$1.46M per product; Vitamin and Mineral lead only because they have 3 products each |
| 8 | **No dependency on a hero product** | Top 5 products = 32.1% of revenue; 13 of 16 products are needed to reach 80% |
| 9 | **Growth and decline pockets** | CAGR 2020-24: Fish Oil +2.7%, Multivitamin +2.4%, Iron +2.2% vs Pre-Workout -4.6%, Vitamin C -3.7%, Creatine -2.4% |
| 10 | **Balanced channels and countries** | iHerb 34.3%, Amazon 33.5%, Walmart 32.2%; Canada 34.3%, UK 33.6%, USA 32.1%; differences not significant (p > 0.3) |
| 11 | **Returns are low** | 1.02% of units; highest in Hydration (1.07%), lowest in Herbal (0.95%) |

---

## Recommendations

1. **Introduce a discount cap.** Because discounts do not lift volume, capping them at **15%** would have kept about **$0.45M (+2.2%)** more net revenue, and a **10% cap about $1.01M (+5.0%)**. Replace blanket discounts with targeted, A/B-tested promotions.
2. **Test small price increases** on top sellers (Biotin, Zinc, Fish Oil), since demand shows no price sensitivity.
3. **Grow through assortment.** Add products to growing lines (Omega, Fat Burner, Hydration) and review the shrinking Performance range (Pre-Workout, Creatine).
4. **Plan for seasonality.** Build stock and campaigns for the June and December peaks, and use promotions to lift the weak November, January and April.
5. **Keep the multi-channel strategy** and rebalance channel budgets every year, because the leading platform changes from year to year.
6. **Watch the 2024-25 slowdown** with the Run-Rate YoY KPI and act early with new launches and subscriptions.

---

## Conclusion

Over 274 weeks the business generated **$22.91M gross and $20.07M net revenue** from **658K units**. Sales are remarkably **stable and evenly spread** across products, categories, platforms and countries. That makes the business resilient, but it is **not growing**, and the run-rate weakened in 2024 and Q1 2025.

The most valuable finding is about **pricing**: neither discounts nor lower prices sell more units, yet 12.4% of gross revenue is discounted away. A disciplined discount policy is the fastest lever for profit. Growth has to come from **assortment expansion** in the rising categories and from **seasonal planning** around the June and December peaks.

---

## How to Run

### 1. Python notebook
```bash
git clone https://github.com/VENOMDANGER2004/Projects.git
cd Projects/Wellness-Supplement-Sales-Analysis
pip install -r requirements.txt
cd notebooks
jupyter lab Supplement_Sales_Analysis.ipynb
```
Running all cells re-creates the files in `data/processed/`.

### 2. Power BI dashboard
1. Install **Power BI Desktop** (Windows).
2. Open `powerbi/Supplement_Sales_Dashboard.pbip`. If your Desktop version asks, enable *File > Options > Preview features > Power BI Project (.pbip) save option*.
3. Click **Refresh**. By default the data loads from this repository's cleaned CSV on GitHub; choose **Anonymous** if Power BI asks for web credentials.
4. *(Optional, offline)* *Transform data > Edit parameters > `CsvSource`* and paste the local path of `data/processed/supplement_sales_clean.csv`.
5. *(Optional)* *File > Save as* a `.pbix` file to get a single-file copy.

The theme (`powerbi/theme/`) and the page backgrounds (`powerbi/backgrounds/`) are also provided separately in case you want to restyle or rebuild a page.

---

## Limitations and Next Steps

- The near-uniform price and discount distributions, the even platform and country split and the absence of any price-volume relationship suggest the Kaggle dataset is **simulated**. The workflow transfers directly to real sales data, but the effect sizes should not be read as real market behaviour.
- The data has no cost information, so profit and margin cannot be measured directly.
- **Next steps:** weekly revenue forecasting (SARIMA or Prophet), price-elasticity modelling on real transaction data, and A/B testing of the discount cap.

---

**Author:** Vaibhav Sharma, B.E. Electronics & Communication Engineering (CS Minor), Thapar Institute of Engineering and Technology
