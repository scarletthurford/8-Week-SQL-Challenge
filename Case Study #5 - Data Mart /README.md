# Case Study #5 - Data Mart

Data Mart is the fifth case study in the 8-week SQL challenge. Please note that all information for this task is from https://8weeksqlchallenge.com/case-study-5/

## Business Task
Data Mart is an online supermarket that specialises in fresh produce. In June 2020 - large scale supply changes were made at Data Mart. All Data Mart products now use sustainable packaging methods in every single step from the farm all the way to the customer.

Danny needs help with quantifying the impact of this change on the sales performance for Data Mart and it’s separate business areas. The key business questions he wants help with answering are the following:
- What was the quantifiable impact of the changes introduced in June 2020?
- Which platform, region, segment and customer types were the most impacted by this change?
- What can we do about future introduction of similar sustainability updates to the business to minimise impact on sales?

Danny has shared a single table `data_mart.weekly_sales` for this task.

### Task Contents
- [Data Cleaning](#data-cleaning)
- [Data Exploration](#data-exploration)
- [Before and After Analysis](#before-and-after-analysis)
- [Bonus Question](#bonus-question)

## Data Cleaning

Before answering Danny's business questions, I cleaned the raw `weekly_sales` data and saved the result as a new table, `data_mart.clean_weekly_sales`. 

The steps were:
- **Date conversion:** `week_date` was stored as a string (e.g. `31/8/20`), so I converted it to a proper `DATE` type.
- **New date columns:** I added `week_number`, `month_number` and `calendar_year` derived from `week_date`.
- **Segment breakdown:** I split the `segment` column into two new columns, `age_band` (Young Adults, Middle Aged, Retirees) and `demographic` (Couples, Families), using the number and letter in each segment code.
- **Missing values:** Null segment values (stored as the text `'null'`) were replaced with `'unknown'` in `segment`, `age_band` and `demographic`.
- **Average transaction value:** I added `avg_transaction`, calculated as `sales / transactions` rounded to 2 decimal places.

```sql
CREATE TABLE data_mart.clean_weekly_sales AS
WITH base AS (
    SELECT 
        TO_DATE(week_date, 'DD/MM/YY') AS week_date,
        region,
        platform,
        CASE
            WHEN segment IS NULL OR segment = 'null' THEN 'unknown'
            ELSE segment
        END AS segment,
        customer_type,
        transactions,
        sales
    FROM data_mart.weekly_sales
)

SELECT
    week_date,
 	  DATE_PART('week', week_date) AS week_number,
  	DATE_PART('month', week_date) AS month_number,
  	DATE_PART('year', week_date) AS calendar_year,
    region,
    platform,
    segment,
    CASE 
    	WHEN segment LIKE '%1' THEN 'Young Adults'
        WHEN segment LIKE '%2' THEN 'Middle Aged'
        WHEN segment LIKE '%3' OR segment LIKE '%4' THEN 'Retirees'
        ELSE 'unknown'
    END AS age_band,
    CASE 
    	WHEN segment LIKE 'C%' THEN 'Couples'
        WHEN segment LIKE 'F%' THEN 'Families'
        ELSE 'unknown'
    END AS demographic,
    customer_type,
    transactions,
    sales,
    ROUND(sales::numeric / transactions, 2) as avg_transaction
FROM base;
```
## Data Exploration

### 1. What day of the week is used for each week_date value?

```sql
SELECT
    TO_CHAR(week_date, 'Day') AS day_of_week
FROM data_mart.clean_weekly_sales
LIMIT 1;
```
#### Results:

| day_of_week | 
| ------------- | 
| Monday | 

### 2. What range of week numbers are missing from the dataset?

```sql
SELECT
    MIN(week_number) AS min_week,
    MAX(week_number) AS max_week,
    COUNT(DISTINCT week_number) AS week_count
FROM clean_weekly_sales;
```

#### Results:

| min_week | max_week | week_count | 
| ------------- | ------------- | ------------- | 
| 12 | 36 | 25 |

Weeks 1-11 and 37-52 are missing.

### 3. How many total transactions were there for each year in the dataset?

```sql
SELECT
    calendar_year,
    SUM(transactions) AS transactions
FROM clean_weekly_sales
GROUP BY calendar_year
ORDER BY calendar_year;
```
| calendar_year | transactions | 
| ------------- | ------------- | 
| 2018 | 346406460 |
| 2019 | 365639285 |
| 2019 | 375813651 |

### 4. What are the total sales for each region for each month?

```sql
SELECT
    region,
    calendar_year,
    TO_CHAR(week_date, 'FMMonth') AS month_name,
    SUM(sales) AS total_sales
FROM data_mart.clean_weekly_sales
GROUP BY region, calendar_year, month_number, TO_CHAR(week_date, 'FMMonth')
ORDER BY region, calendar_year, month_number;
```

#### Example of results:

| region | calendar_year | month_name | total_sales | 
| ------------- | ------------- | ------------- | ------------- | 
| AFRICA | 2018 | March | 130542213 |
| AFRICA | 2018 | April | 650194751 |
| AFRICA | 2018 | May | 522814997 | 
| AFRICA | 2018 | June | 519127094 | 
| AFRICA | 2018 | July | 674135866 |

### 5. What is the total count of transactions for each platform?

```sql
SELECT
    platform,
    COUNT(transactions) AS transaction_count
FROM data_mart.clean_weekly_sales
GROUP BY platform;
```

#### Results:

| platform | transaction_count | 
| ------------- | ------------- | 
| Shopify | 8549 |
| Retail | 8568 |


### 6. What is the percentage of sales for Retail vs Shopify for each month?

```sql
SELECT
    calendar_year,
    TO_CHAR(week_date, 'FMMonth') AS month_name,
    ROUND(100.0 * SUM(CASE WHEN platform = 'Retail'  THEN sales END) / SUM(sales), 2) AS retail_percentage,
    ROUND(100.0 * SUM(CASE WHEN platform = 'Shopify' THEN sales END) / SUM(sales), 2) AS shopify_percentage
FROM data_mart.clean_weekly_sales
GROUP BY calendar_year, month_number, TO_CHAR(week_date, 'FMMonth')
ORDER BY calendar_year, month_number;
```

#### Example of results:

| calendar_year | month_name | retail_percentage | shopify_percentage | 
| ------------- | ------------- | ------------- | ------------- | 
| 2018 | March | 97.92 | 2.08 |
| 2018 | April | 97.93 | 2.07 |
| 2018 | May | 97.73 | 2.27 |
| 2018 | June | 97.76 | 2.24 |
| 2018 | July | 97.75 | 2.25 |

### 7. What is the percentage of sales by demographic for each year in the dataset?

```sql
SELECT
    calendar_year,
    ROUND(100.0 * SUM(CASE WHEN demographic = 'Couples'  THEN sales END) / SUM(sales), 2) AS couples_percentage,
    ROUND(100.0 * SUM(CASE WHEN demographic = 'Families' THEN sales END) / SUM(sales), 2) AS families_percentage
FROM data_mart.clean_weekly_sales
GROUP BY calendar_year
ORDER BY calendar_year;
```

#### Results:

| calendar_year | couples_percentage | families_percentage |
| ------------- | ------------- | ------------- | 
| 2018 | 26.38 | 31.99 |
| 2019 | 27.28 | 32.47 |
| 2020 | 28.72 | 32.73 |

### 8. Which age_band and demographic values contribute the most to Retail sales?

```sql
WITH retail AS (
    SELECT
        age_band,
        demographic,
        SUM(sales) AS total_sales,
        ROUND(100.0 * SUM(sales) / SUM(SUM(sales)) OVER (), 2) AS pct_of_retail_sales
    FROM data_mart.clean_weekly_sales
    WHERE platform = 'Retail'
    GROUP BY age_band, demographic
)
SELECT *
FROM retail
WHERE age_band <> 'unknown' AND demographic <> 'unknown'
ORDER BY total_sales DESC;
```

#### Results:

| age_band | demographic | total_sales | pct_of_retail_sales |
| ------------- | ------------- | ------------- | ------------- | 
| Retirees | Families | 6634686916 | 16.73 |
| Retirees | Couples | 6370580014 | 16.07 | 
| Middle Aged | Families | 4354091554 | 10.98 |
| Young Adults | Couples | 2602922797 | 6.56 |
| Middle Aged | Couples | 1854160330 | 4.68 | 
| MYoung Adults | Families | 1770889293 | 4.47 |

Retirees and families contribute most to Retail sales.

### 9. Can we use the avg_transaction column to find the average transaction size for each year for Retail vs Shopify? If not - how would you calculate it instead?

`avg_transaction` can't be used because averaging row-level averages ignores how many transactions each row represents. Instead, I divided total sales by total transactions for each platform and year.

```sql
SELECT
    platform,
    calendar_year,
    ROUND(SUM(sales::numeric) / SUM (transactions), 2) AS avg_transaction_size
FROM data_mart.clean_weekly_sales 
GROUP BY platform, calendar_year
ORDER BY calendar_year, platform;
```

#### Results:

 platform | calendar_year | avg_transaction_size | 
| ------------- | ------------- | ------------- |
| Retail | 2018 | 6634686916 | 36.56 |
| Shopify | 2018 | 6370580014 | 192.48 | 
| Retail | 2019 | 4354091554 | 36.83 |
| Shopify | 2019 | 2602922797 | 183.36 |
| Retail | 2020 | 1854160330 | 36.56 | 
| Shopify | 2020 | 1770889293 | 179.03 |

## Before and After Analysis

### 1. What are the total sales for the 4 weeks before and after 2020-06-15? What is the growth or reduction rate in actual values and percentage of sales?

```sql
WITH four_week_windows AS (
    SELECT
        SUM(CASE
            WHEN week_date >= DATE '2020-06-15' - 28 AND week_date <  DATE '2020-06-15' THEN sales
        END) AS before_sales,
        SUM(CASE
            WHEN week_date >= DATE '2020-06-15' AND week_date <  DATE '2020-06-15' + 28 THEN sales
        END) AS after_sales
    FROM data_mart.clean_weekly_sales
    WHERE calendar_year = 2020
)

SELECT
    before_sales,
    after_sales,
    after_sales - before_sales AS change_in_sales,
    ROUND(100.0 * (after_sales - before_sales) / before_sales, 2) AS pct_change
FROM four_week_windows;
```

#### Results:

| before_sales | after_sales | change_in_sales | pct_change |
| ------------- | ------------- | ------------- | ------------- |
| 2345878357 | 2318994169 |	-26884188 |	-1.15 |

Sales in the 4 weeks after the change were $2,318,994,169, compared with $2,345,878,357 in the 4 weeks before, a change of -$26,884,188 (-1.15%). However, this only shows what happened after the change, not that the packaging caused it, since other factors, such as seasonality, could also be involved.

### 2. What about the entire 12 weeks before and after? 

```sql
WITH twelve_week_windows AS (
    SELECT
        SUM(CASE
            WHEN week_date >= DATE '2020-06-15' - 84 AND week_date <  DATE '2020-06-15' THEN sales
        END) AS before_sales,
        SUM(CASE
            WHEN week_date >= DATE '2020-06-15' AND week_date <  DATE '2020-06-15' + 84 THEN sales
        END) AS after_sales
    FROM data_mart.clean_weekly_sales
    WHERE calendar_year = 2020
)
SELECT
    before_sales,
    after_sales,
    after_sales - before_sales AS change_in_sales,
    ROUND(100.0 * (after_sales - before_sales) / before_sales, 2) AS pct_change
FROM twelve_week_windows;
```
#### Results:
| before_sales | after_sales | change_in_sales | pct_change |
| ------------- | ------------- | ------------- | ------------- |
| 7126273147 | 6973947753 |	-152325394 | -2.14 |

There is an even bigger reduction in sales from 12 weeks after the change, $6,973,947,753, compared with $7,126,273,147 in the 12 weeks before the change. This implies that new packaging does not always guarantee positive results, as customers may not recognise the product due to the new packaging.

### 3. How do the sale metrics for these 2 periods before and after compare with the previous years in 2018 and 2019?

**Part 1: How do the sale metrics for 4 weeks before and after compare with the previous years?**

```sql
WITH four_week_windows AS (
    SELECT
        calendar_year,
        SUM(CASE
            WHEN week_date >= MAKE_DATE(calendar_year::int, 6, 15) - 28 AND week_date <  MAKE_DATE(calendar_year::int, 6, 15) THEN sales
        END) AS before_sales,
        SUM(CASE
            WHEN week_date >= MAKE_DATE(calendar_year::int, 6, 15) AND week_date <  MAKE_DATE(calendar_year::int, 6, 15) + 28 THEN sales
        END) AS after_sales
    FROM data_mart.clean_weekly_sales
    GROUP BY calendar_year
)

SELECT
    calendar_year,
    before_sales,
    after_sales,
    after_sales - before_sales AS change_in_sales,
    ROUND(100.0 * (after_sales - before_sales) / before_sales, 2) AS pct_change
FROM four_week_windows
ORDER BY calendar_year;
```

#### Results:

| calendar_year |	before_sales	| after_sales	| change_in_sales	| pct_change |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 2018 | 2125140809 | 2129242914 | 4102105 | 0.19 |
| 2019 | 2249989796 | 2252326390 | 2336594 | 0.10 |
| 2020 | 2345878357 | 2318994169 | -26884188 | -1.15 |

In 2018, there was an increase of 0.19% in sales, and in 2019, there was a growth of 0.10% in sales. However, in 2020, the sales variance amounted to $26,884,188, indicating a significant negative change of -1.15%. 

**Part 2: How do the sale metrics for 12 weeks before and after compare with the previous years?**

```sql
WITH twelve_week_windows AS (
    SELECT
        calendar_year,
        SUM(CASE
            WHEN week_date >= MAKE_DATE(calendar_year::int, 6, 15) - 84 AND week_date <  MAKE_DATE(calendar_year::int, 6, 15) THEN sales
        END) AS before_sales,
        SUM(CASE
            WHEN week_date >= MAKE_DATE(calendar_year::int, 6, 15) AND week_date < MAKE_DATE(calendar_year::int, 6, 15) + 84 THEN sales
        END) AS after_sales
    FROM data_mart.clean_weekly_sales
    GROUP BY calendar_year
)

SELECT
    calendar_year,
    before_sales,
    after_sales,
    after_sales - before_sales AS change_in_sales,
    ROUND(100.0 * (after_sales - before_sales) / before_sales, 2) AS pct_change
FROM twelve_week_windows
ORDER BY calendar_year;
```
#### Results:

| calendar_year | before_sales | after_sales | change_in_sales | pct_change |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| 2018 | 6396562317 | 6500818510 | 104256193 | 1.63 |
| 2019 | 6883386397 | 6862646103 | -20740294 | -0.30 |
| 2020 | 7126273147 | 6973947753 | -152325394 | -2.14 |

##  Bonus Question

### Which areas of the business have the highest negative impact in sales metrics performance in 2020 for the 12 week before and after period?
  
The bonus question uses the same 12-week before/after query as Q2 in [Before and After Analysis](#before-and-after-analysis), but grouped by each of these segments instead of overall:
- `region`
- `platform`
- `age_band`
- `demographic`
- `customer_type`

For example, for `region`:
```sql
WITH twelve_week_windows AS (
    SELECT
  		region,
        SUM(CASE
            WHEN week_date >= DATE '2020-06-15' - 84 AND week_date <  DATE '2020-06-15' THEN sales
        END) AS before_sales,
        SUM(CASE
            WHEN week_date >= DATE '2020-06-15' AND week_date <  DATE '2020-06-15' + 84 THEN sales
        END) AS after_sales
    FROM data_mart.clean_weekly_sales
    WHERE calendar_year = 2020
  	GROUP BY region
)
SELECT
    region,
    ROUND(100.0 * (after_sales - before_sales) / before_sales, 2) AS pct_change
FROM twelve_week_windows
ORDER BY pct_change;
```

#### Region results:

| region | pct_change | 
| ------------- | ------------- |
| ASIA | -3.26 |
| OCEANIA |	-3.03 |
| SOUTH AMERICA	| -2.15 |
| CANADA | -1.92 |
| USA | -1.60 |

#### Platform results:

| platform | pct_change |
| ------------- | ------------- |
| Retail | -2.43 |
| Shopify | 7.18 |

#### Age band results:

| age_band | pct_change |
| ------------- | ------------- |
| unknown | -3.34 |
| Middle Aged | -1.97 |
| Retirees | -1.23 |
| Young Adults | -0.92 | 

#### Demographic results:

| demographic | pct_change |
| ------------- | ------------- |
| unknown | -3.34 |
| Families | -1.82 | 
| Couples | -0.87 |

#### Customer type results:

| customer_type | pct_change | 
| ------------- | ------------- |
| Guest | -3.00 |
| Existing | -2.27 |
| New | 1.01 |

Twelve weeks after the packaging change, sales fell across every region, age band, and demographic. The split by platform shows the biggest difference: Retail sales fell 2.43% while Shopify grew 7.18%. By customer type, Guest and Existing customers bought less (-3.00% and -2.27%), while New customers grew slightly (+1.01%). 

Since the drop is concentrated in Retail, and in Guest and Existing customers, Danny’s team at Data Mart might want to look at how the new packaging was received in physical stores and whether loyal or repeat customers reacted differently.
