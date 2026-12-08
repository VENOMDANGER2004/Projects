# DAX Measures

All measures live in the `Sales` table of the semantic model (`Supplement_Sales_Dashboard.SemanticModel/model.bim`) and are grouped into display folders.

## Revenue

### Gross Revenue

Units x list price, before discounts. Format: `$#,0`

```dax
Gross Revenue =
SUM ( Sales[Gross Revenue Amount] )
```

### Net Revenue

Revenue after discounts. Format: `$#,0`

```dax
Net Revenue =
SUM ( Sales[Net Revenue Amount] )
```

### Discount Amount

Revenue given away as discounts. Format: `$#,0`

```dax
Discount Amount =
SUM ( Sales[Discount Value] )
```

### Avg Discount %

Revenue-weighted discount rate. Format: `0.0%`

```dax
Avg Discount % =
DIVIDE ( [Discount Amount], [Gross Revenue] )
```

### Revenue Share %

Share of gross revenue within the current slicer selection. Format: `0.0%`

```dax
Revenue Share % =
DIVIDE ( [Gross Revenue], CALCULATE ( [Gross Revenue], ALLSELECTED ( Products ) ) )
```

## Volume

### Units Sold

Units sold. Format: `#,0`

```dax
Units Sold =
SUM ( Sales[Qty Sold] )
```

### Units Returned

Units returned. Format: `#,0`

```dax
Units Returned =
SUM ( Sales[Qty Returned] )
```

### Return Rate %

Units returned / units sold. Format: `0.00%`

```dax
Return Rate % =
DIVIDE ( [Units Returned], [Units Sold] )
```

### Avg Selling Price

Gross revenue per unit. Format: `$#,0.00`

```dax
Avg Selling Price =
DIVIDE ( [Gross Revenue], [Units Sold] )
```

### Avg Units per Listing

Average units per product-week row. Format: `#,0.0`

```dax
Avg Units per Listing =
AVERAGE ( Sales[Qty Sold] )
```

## Time

### Weeks in Period

Weekly reporting dates in the date context (ignores product, platform and country filters). Format: `#,0`

```dax
Weeks in Period =
CALCULATE ( DISTINCTCOUNT ( Sales[Date] ), REMOVEFILTERS ( Sales ), REMOVEFILTERS ( Products ) )
```

### Avg Weekly Revenue

Gross revenue per week: the run-rate used for fair year-over-year comparison. Format: `$#,0`

```dax
Avg Weekly Revenue =
DIVIDE ( [Gross Revenue], [Weeks in Period] )
```

### Peak Week Revenue

Highest single-week gross revenue. Format: `$#,0`

```dax
Peak Week Revenue =
MAXX ( VALUES ( Sales[Date] ), [Gross Revenue] )
```

### Run-Rate YoY %

Average weekly revenue vs the prior year. Uses the selected year, or the latest full year when none is selected. Format: `+0.0%;-0.0%;0.0%`

```dax
Run-Rate YoY % =
VAR _year =
    IF (
        HASONEVALUE ( 'Calendar'[Year] ),
        VALUES ( 'Calendar'[Year] ),
        MAXX (
            FILTER (
                ALL ( 'Calendar'[Year] ),
                VAR _y = 'Calendar'[Year]
                RETURN
                    CALCULATE ( [Weeks in Period], REMOVEFILTERS ( 'Calendar' ), 'Calendar'[Year] = _y ) >= 52
            ),
            'Calendar'[Year]
        )
    )
VAR _current =
    CALCULATE ( [Avg Weekly Revenue], REMOVEFILTERS ( 'Calendar' ), 'Calendar'[Year] = _year )
VAR _previous =
    CALCULATE ( [Avg Weekly Revenue], REMOVEFILTERS ( 'Calendar' ), 'Calendar'[Year] = _year - 1 )
RETURN
    IF ( NOT ISBLANK ( _previous ), DIVIDE ( _current - _previous, _previous ) )
```

### Rolling 13W Avg Revenue

13-week rolling average of weekly gross revenue. Format: `$#,0`

```dax
Rolling 13W Avg Revenue =
VAR _end = MAX ( 'Calendar'[Date] )
VAR _window = DATESINPERIOD ( 'Calendar'[Date], _end, -91, DAY )
VAR _weeks = CALCULATE ( [Weeks in Period], _window )
VAR _revenue = CALCULATE ( [Gross Revenue], _window )
RETURN
    IF ( NOT ISBLANK ( [Gross Revenue] ) && _weeks = 13, DIVIDE ( _revenue, 13 ) )
```

### Seasonality vs Avg %

Average weekly revenue of the period vs the average week of the whole selection. Format: `+0.0%;-0.0%;0.0%`

```dax
Seasonality vs Avg % =
VAR _overall = CALCULATE ( [Avg Weekly Revenue], ALLSELECTED ( 'Calendar' ) )
RETURN
    IF ( NOT ISBLANK ( [Avg Weekly Revenue] ), DIVIDE ( [Avg Weekly Revenue], _overall ) - 1 )
```

### Above Avg Month %

Seasonality index when above the average week (teal bars). Format: `+0.0%;-0.0%;0.0%`

```dax
Above Avg Month % =
VAR _d = [Seasonality vs Avg %] RETURN IF ( _d >= 0, _d )
```

### Below Avg Month %

Seasonality index when below the average week (orange bars). Format: `+0.0%;-0.0%;0.0%`

```dax
Below Avg Month % =
VAR _d = [Seasonality vs Avg %] RETURN IF ( _d < 0, _d )
```

## Product

### Active Products

Products with sales in the current context. Format: `0`

```dax
Active Products =
DISTINCTCOUNT ( Sales[Product] )
```

### Revenue per Product

Gross revenue divided by the number of products. Format: `$#,0`

```dax
Revenue per Product =
DIVIDE ( [Gross Revenue], [Active Products] )
```

### Top Product

Product with the highest gross revenue.

```dax
Top Product =
MAXX (
    TOPN ( 1, FILTER ( VALUES ( Products[Product] ), NOT ISBLANK ( [Gross Revenue] ) ), [Gross Revenue] ),
    Products[Product]
)
```

### Top 5 Product Share %

Share of gross revenue earned by the five best products. Format: `0.0%`

```dax
Top 5 Product Share % =
DIVIDE (
    SUMX ( TOPN ( 5, VALUES ( Products[Product] ), [Gross Revenue] ), [Gross Revenue] ),
    [Gross Revenue]
)
```

## Channel

### Amazon Revenue

Gross revenue on Amazon. Format: `$#,0`

```dax
Amazon Revenue =
CALCULATE ( [Gross Revenue], KEEPFILTERS ( Sales[Platform] = "Amazon" ) )
```

### Walmart Revenue

Gross revenue on Walmart. Format: `$#,0`

```dax
Walmart Revenue =
CALCULATE ( [Gross Revenue], KEEPFILTERS ( Sales[Platform] = "Walmart" ) )
```

### iHerb Revenue

Gross revenue on iHerb. Format: `$#,0`

```dax
iHerb Revenue =
CALCULATE ( [Gross Revenue], KEEPFILTERS ( Sales[Platform] = "iHerb" ) )
```

### Leading Platform

Platform with the highest gross revenue.

```dax
Leading Platform =
MAXX (
    TOPN ( 1, FILTER ( VALUES ( Sales[Platform] ), NOT ISBLANK ( [Gross Revenue] ) ), [Gross Revenue] ),
    Sales[Platform]
)
```
