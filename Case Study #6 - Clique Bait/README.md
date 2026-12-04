# Case Study #6 - Clique Bait

Clique Bait is the sixth case study in the 8-week SQL challenge. Please note that all information for this task is from https://8weeksqlchallenge.com/case-study-6/

## Business Task



### Task Contents
- [Digital Analysis](#digital-analysis)
  
## Digital Analysis

### 1. How many users are there?

```sql
SELECT
    COUNT(DISTINCT user_id) as user_count
FROM clique_bait.users;
```

#### Results:

| user_count | 
| ------------- | 
| 500 |

### 2. How many cookies does each user have on average?

```sql
WITH cookie_count AS (
    SELECT
        user_id,
        COUNT(cookie_id) AS c_count
    FROM clique_bait.users
	  GROUP BY user_id
)

SELECT
    ROUND(AVG(c_count), 0) AS avg_cookie_count
FROM cookie_count;
```

#### Results:
| avg_cookie_count | 
| ------------- | 
| 4 |

### 3. What is the unique number of visits by all users per month?

```sql
SELECT
    EXTRACT(MONTH FROM event_time) AS month_number,
    COUNT(DISTINCT visit_id) AS unique_visits
FROM clique_bait.events
GROUP BY EXTRACT(MONTH FROM event_time);
```

#### Results:
| month_number | unique_visits |
| ------------- | ------------- | 
| 1 | 876 |
| 2 | 1488 |
| 3 | 916 |
| 4 | 248 | 
| 5 | 36 |

### 4. What is the number of events for each event type?

```sql
SELECT
    event_type,
    COUNT(visit_id) AS event_count
FROM clique_bait.events
GROUP BY event_type
ORDER BY event_type;
```

#### Results:
| event_type | event_count |
| ------------- | ------------- | 
| 1 | 20928 |
| 2 | 8451 |
| 3 | 1777 |
| 4 | 876 | 
| 5 | 702 |

### 5. What is the percentage of visits that have a purchase event?

```sql 
SELECT
    100 * COUNT(DISTINCT visit_id) / (SELECT COUNT(DISTINCT visit_id) FROM clique_bait.events) AS percentage_purchase
FROM clique_bait.events
WHERE event_type = 3;
```

#### Results:   
| percentage_purchase | 
| ------------- | 
| 49 | 

### 6. What is the percentage of visits which view the checkout page but do not have a purchase event?

```sql

WITH checkout_purchase AS (
    SELECT
        visit_id,
        MAX(CASE WHEN event_type = 1 AND page_id = 12 THEN 1 ELSE 0 END) AS checkout_visit,
        MAX(CASE WHEN event_type = 3 THEN 1 ELSE 0 END) AS purchase
    FROM clique_bait.events
    GROUP BY visit_id
)

SELECT
    ROUND(100 * (1 - (SUM(purchase)::numeric/SUM(checkout_visit))), 2) AS pct_checkout_no_purchase;
FROM checkout_purchase;
```

#### Results:  
| pct_checkout_no_purchase | 
| ------------- | 
| 15.50 | 

### 7. What are the top 3 pages by number of views?

```sql
SELECT
    p.page_name,
    COUNT(e.page_id) AS page_views
FROM clique_bait.events AS e
JOIN clique_bait.page_hierarchy AS p
    ON e.page_id = p.page_id
WHERE e.event_type = 1
GROUP BY p.page_name
ORDER BY page_views DESC
LIMIT 3;
```

#### Results:  
| page_name | page_views |
| ------------- | ------------- | 
| All Products | 3174 |
| Checkout | 2103 | 
| Home Page	| 1782 |

### 8. What is the number of views and cart adds for each product category?

```sql
SELECT
    p.product_category,
    SUM(CASE WHEN e.event_type = 1 THEN 1 ELSE 0 END) as page_views,
    SUM(CASE WHEN e.event_type = 2 THEN 1 ELSE 0 END) as cart_adds
FROM clique_bait.events AS e
JOIN clique_bait.page_hierarchy AS p
    ON e.page_id = p.page_id
WHERE p.product_category IS NOT NULL
GROUP BY p.product_category;
```

#### Results:  
| product_category | page_views | cart_adds |
| ------------- | ------------- | ------------- | 
| Luxury | 3032 | 1870
| Shellfish | 3792 | 3792 |
| Fish | 4633 | 2789 |


