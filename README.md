# Swiggy_Restaurant_data-analysis----Sql
Exploratory Data Analysis of Swiggy restaurant data using PostgreSQL &amp; vs-code to identify city-wise performance, restaurant performance  ratings, pricing patterns, and delivery efficiency.


**PostgreSQL | SQL Data Analyst Portfolio Project**

## 1. Project Overview

analyzed Swiggy restaurant data using PostgreSQL to explore restaurant coverage, listed-price patterns, food-category distribution, customer ratings, and delivery-time characteristics across Indian cities.

The project demonstrates practical SQL skills in data cleaning, data validation, exploratory data analysis, aggregation, ranking, and segmentation.

The objective is to transform raw restaurant listing data into meaningful insights that support data-driven business understanding and decision-making.


## 2. Business Objectives

- Analyze restaurant listing coverage across cities.
- Identify cities with the highest listing count and listed-price contribution.
- Understand food-type and food-category distribution.
- Evaluate restaurant ratings and delivery-time patterns.
- Identify restaurant names with multiple listing records.
- Perform restaurant ranking and segmentation using SQL.
- Generate business insights and recommendations.

## 3. Tools & Technologies

| Tool | Purpose |
|---|---|
| PostgreSQL | SQL querying and analysis |
| SQL | Data cleaning, transformation, aggregation, and ranking |
| CSV | Source dataset |
| pgAdmin | Database management and query execution |

## 4. Dataset Description

| Dataset Information | Details |
|---|---|
| Source file | `swiggy.csv` |
| SQL table | `swiggy_ord` |
| Total records | 8,680 |
| Total columns | 10 |
| Cities | 9 |
| Distinct restaurant names | 7,865 |

### Dataset Columns

| Column | Description |
|---|---|
| ID | Listing identifier |
| Area | Restaurant area |
| City | City where the restaurant is listed |
| Restaurant | Restaurant name |
| Price | Listed price value |
| Avg ratings | Average restaurant rating |
| Total ratings | Rating count shown in the source |
| Food type | Food types offered |
| Address | Restaurant address |
| Delivery time | Estimated delivery time in minutes |

## 5. Data Cleaning & Validation

Data-quality checks were performed before conducting the analysis.

### Validation Results

| Validation Check | Result |
|---|---:|
| Total records | 8,680 |
| Unique IDs | 8,680 |
| Duplicate IDs | 0 |
| Exact duplicate rows | 0 |
| Missing values | 0 |
| Negative prices | 0 |
| Ratings outside 0–5 | 0 |
| Non-positive delivery times | 0 |

### Data Cleaning Activities

1. Checked duplicate IDs and exact duplicate records.
2. Validated missing values and numeric ranges for price, rating, and delivery time.
3. Classified food types, ratings, and delivery-time values for analysis.

**Validation status:** The dataset passed the basic checks listed above. No records were removed or imputed during this analysis.

## 6. Overall Business KPIs

| KPI | Result |
|---|---:|
| Total records | 8,680 |
| Distinct restaurant names | 7,865 |
| Distinct cities | 9 |
| revenue | ₹30,24,498 |
| Average order value | ₹348.44 |
| Average rating | 3.66 / 5 |
| Average delivery time | 53.97 minutes |


## 7. City-Level Performance Analysis

### City Performance Results

| City | Records | Listed-Price Total | Price Contribution | Avg Rating | Avg Delivery |
|---|---:|---:|---:|---:|---:|
| Mumbai | 1,277 | ₹5,02,876 | 16.63% | 3.60 | 48.32 min |
| Kolkata | 1,346 | ₹4,87,648 | 16.12% | 3.70 | 67.81 min |
| Chennai | 1,106 | ₹3,94,010 | 13.03% | 3.78 | 58.97 min |
| Pune | 1,090 | ₹3,85,602 | 12.75% | 3.55 | 55.85 min |
| Bangalore | 946 | ₹3,61,868 | 11.96% | 3.76 | 50.53 min |
| Hyderabad | 1,075 | ₹3,22,421 | 10.66% | 3.70 | 49.93 min |
| Ahmedabad | 717 | ₹2,28,098 | 7.54% | 3.60 | 44.71 min |
| Delhi | 611 | ₹2,03,647 | 6.73% | 3.53 | 50.73 min |
| Surat | 512 | ₹1,38,328 | 4.57% | 3.58 | 48.48 min |

### Key City Insights

1. Kolkata has the highest listing count, with **1,346 records**.
2. Mumbai has the highest summed listed-price value at **₹5,02,876**, contributing **16.63%**.
3. Ahmedabad has the shortest average delivery time at **44.71 minutes**, while Kolkata has the longest at **67.81 minutes**.

## 8. Restaurant Performance Analysis

### Top Restaurant Names by Listing Count

| Restaurant | Records | Listed-Price Total | Avg Rating | Avg Delivery |
|---|---:|---:|---:|---:|
| La Pino'Z Pizza | 13 | ₹4,420 | 4.12 | 45.15 min |
| Baskin Robbins | 10 | ₹2,850 | 4.14 | 37.10 min |
| Nic Natural Ice Creams | 10 | ₹1,200 | 4.59 | 35.90 min |
| Subway | 10 | ₹3,500 | 4.28 | 38.10 min |
| Behrouz Biryani | 9 | ₹4,500 | 4.18 | 43.11 min |
| Keventers - Milkshakes And Desserts | 9 | ₹2,700 | 4.33 | 47.44 min |
| Kfc | 9 | ₹3,650 | 4.12 | 44.67 min |
| Natural Ice Cream | 9 | ₹1,350 | 4.60 | 35.67 min |
| Oven Story Pizza | 9 | ₹5,400 | 3.99 | 46.89 min |
| Pizza Hut | 9 | ₹3,300 | 3.72 | 38.44 min |

### Top Restaurant Names by Listed-Price Total

| Restaurant | Records | Listed-Price Total | Avg Listed Price | Avg Rating |
|---|---:|---:|---:|---:|
| Oven Story Pizza | 9 | ₹5,400 | ₹600.00 | 3.99 |
| Mainland China | 6 | ₹5,150 | ₹858.33 | 4.37 |
| Barbeque Nation | 8 | ₹4,800 | ₹600.00 | 3.62 |
| Behrouz Biryani | 9 | ₹4,500 | ₹500.00 | 4.18 |
| La Pino'Z Pizza | 13 | ₹4,420 | ₹340.00 | 4.12 |

### Key Restaurant Insights

1. La Pino'Z Pizza has the highest  count, with **13 records**.
2. Oven Story Pizza has the highest summed listed-price value among restaurant names at **₹5,400**.
3. Only four restaurant names have at least 10 listing records.

## 9. Food-Type & Category Analysis

Food types were classified into broader categories using SQL `CASE WHEN` statements.

### Food Category Results

| Food Category | Records | Listed-Price Total | Record Share | Price Contribution |
|---|---:|---:|---:|---:|
| Main Course (Indian) | 3,533 | ₹12,78,371 | 40.70% | 42.27% |
| Main Course (Global) | 2,143 | ₹8,97,090 | 24.69% | 29.66% |
| Desserts & Bakes | 1,006 | ₹2,87,311 | 11.59% | 9.50% |
| Snacks & Fast Food | 970 | ₹2,63,372 | 11.18% | 8.71% |
| Other | 805 | ₹2,47,446 | 9.27% | 8.18% |
| Beverages | 223 | ₹50,908 | 2.57% | 1.68% |

### Top Food Types by Listing Count

| Food Type | Records | Listed-Price Total | Avg Rating | Avg Delivery |
|---|---:|---:|---:|---:|
| Indian | 389 | ₹1,19,219 | 3.54 | 55.52 min |
| Chinese | 277 | ₹94,255 | 3.41 | 55.63 min |
| North Indian | 246 | ₹83,027 | 3.57 | 52.62 min |
| Fast Food | 240 | ₹61,467 | 3.56 | 53.79 min |
| South Indian | 228 | ₹51,955 | 3.86 | 52.71 min |
| Indian,Chinese | 106 | ₹41,880 | 3.49 | 54.21 min |
| Desserts | 106 | ₹34,200 | 3.64 | 52.48 min |
| North Indian,Chinese | 99 | ₹38,850 | 3.75 | 52.14 min |
| Bakery | 90 | ₹29,049 | 3.45 | 55.21 min |
| Beverages | 82 | ₹18,950 | 3.49 | 56.82 min |

### Key Food Insights

1. Main Course (Indian) is the largest category, representing **40.70% of records**.
2. Main Course (Indian) contributes **42.27%** of the summed listed-price value.
3. Indian is the most frequent individual food-type value, with **389 records**.

## 10. Customer Rating Analysis

Ratings were classified into the following categories:

- **Excellent:** 4.5 and above
- **Good:** 4.0–4.49
- **Average:** 3.5–3.99
- **Low:** Below 3.5

### Rating Segmentation Results

| Rating Category | Restaurant Names* | Records | Record Share | Listed-Price Total |
|---|---:|---:|---:|---:|
| Low | 3,423 | 3,521 | 40.56% | ₹11,40,602 |
| Good | 3,027 | 3,343 | 38.51% | ₹12,59,519 |
| Average | 1,102 | 1,154 | 13.29% | ₹3,63,445 |
| Excellent | 601 | 662 | 7.63% | ₹2,60,932 |


### Key Rating Insights

1. The Low rating category contains **3,521 records**, representing **40.56%** of the dataset.
2. Good-rated records account for **38.51%** of the dataset.
3. The overall average rating is **3.66 out of 5**.

## 11. Delivery-Time Analysis

Delivery time was classified into three categories:

- **Fast:** 30 minutes or less
- **Moderate:** 31–45 minutes
- **Slow:** Above 45 minutes

### Delivery-Time Results

| Delivery Category | Records | Record Share | Avg Delivery | Avg Rating | Avg Listed Price |
|---|---:|---:|---:|---:|---:|
| Slow | 6,119 | 70.50% | 60.75 min | 3.61 | ₹360.61 |
| Moderate | 2,345 | 27.02% | 38.65 min | 3.73 | ₹324.31 |
| Fast | 216 | 2.49% | 28.10 min | 4.12 | ₹265.88 |

### Key Delivery Insights

1. The Slow category contains **6,119 records**, representing **70.50%** of the dataset.
2. Fast-category records have an average rating of **4.12**, compared with **3.61** for Slow-category records.
3. The average delivery time for the Slow category is **60.75 minutes**.


## 12. Top 3 Restaurant Names in Each City

Restaurant names were ranked within each city using `ROW_NUMBER()` based on summed listed-price value.

| City | Rank | Restaurant | Records | Listed-Price Total |
|---|---:|---|---:|---:|
| Ahmedabad | 1 | Green House - The House Of Mg | 1 | ₹1,500 |
| Ahmedabad | 2 | M.A.D By Tomato'S | 1 | ₹1,200 |
| Ahmedabad | 3 | The Blue Oven | 2 | ₹1,200 |
| Bangalore | 1 | Itc Windsor - Gourmet Couch | 1 | ₹2,500 |
| Bangalore | 2 | Lubov Patisserie By Frozen Bottle | 1 | ₹2,000 |
| Bangalore | 3 | Raffaele'S Ristorante Pizzeria | 2 | ₹1,600 |
| Chennai | 1 | Malgudi - The Savera Hotel | 1 | ₹2,500 |
| Chennai | 2 | Nasi And Mee | 2 | ₹2,400 |
| Chennai | 3 | Chin Chin - The Residency | 1 | ₹1,900 |
| Delhi | 1 | Dine House By Eleven Course | 1 | ₹1,650 |
| Delhi | 2 | Wok In The Clouds | 1 | ₹1,500 |
| Delhi | 3 | Daryaganj - By The Inventors Of Butter Chicken And Dal Makhani | 1 | ₹1,200 |
| Hyderabad | 1 | Palace Heights | 1 | ₹1,700 |
| Hyderabad | 2 | Bluefox | 2 | ₹1,600 |
| Hyderabad | 3 | Mashallah Bait Al Mandi The Arabian Restaurant | 1 | ₹1,600 |
| Kolkata | 1 | Kaafila | 1 | ₹1,600 |
| Kolkata | 2 | Afraa Lounge | 1 | ₹1,500 |
| Kolkata | 3 | Cafe Offbeat - Up There | 1 | ₹1,500 |
| Mumbai | 1 | Origami Japanese & Korean Restaurant | 1 | ₹2,500 |
| Mumbai | 2 | Cafe Delhi Heights | 1 | ₹2,000 |
| Mumbai | 3 | Yauatcha | 1 | ₹2,000 |
| Pune | 1 | Conrad Pune | 1 | ₹2,000 |
| Pune | 2 | Origins | 1 | ₹1,600 |
| Pune | 3 | Hapaa - Asian Stir | 1 | ₹1,500 |
| Surat | 1 | La Pino'Z Pizza | 5 | ₹1,700 |
| Surat | 2 | K.G.N.Biryani Centre | 1 | ₹978 |
| Surat | 3 | Zhingalala | 1 | ₹900 |


## 13. Restaurant Listing-Record Share

This analysis calculates each restaurant name's share of the dataset's distinct listing IDs.

| Restaurant | Records | Listing-Record Share |
|---|---:|---:|
| La Pino'Z Pizza | 13 | 0.15% |
| Subway | 10 | 0.12% |
| Nic Natural Ice Creams | 10 | 0.12% |
| Baskin Robbins | 10 | 0.12% |
| Oven Story Pizza | 9 | 0.10% |
| Keventers - Milkshakes And Desserts | 9 | 0.10% |
| Natural Ice Cream | 9 | 0.10% |
| Kfc | 9 | 0.10% |
| Behrouz Biryani | 9 | 0.10% |
| Pizza Hut | 9 | 0.10% |

## 14. Restaurant Segmentation

Restaurant names were segmented based on listing-record count and average rating compared with the analysis benchmarks.

### Segmentation Benchmarks

- Average records per restaurant name: **1.10**
- Average restaurant-name rating: **3.66**

### Segment Distribution

| Segment | Restaurant Names | Share |
|---|---:|---:|
| Low Records – High Rating | 4,030 | 51.24% |
| Low Records – Low Rating | 3,419 | 43.47% |
| High Records – High Rating | 290 | 3.69% |
| High Records – Low Rating | 126 | 1.60% |

### Key Segmentation Insights

1. Low Records – High Rating is the largest segment, with **4,030 restaurant names**.
2. Low Records – Low Rating contains **3,419 restaurant names**.
3. High Records – High Rating contains **290 restaurant names**.



## 15. SQL Analysis Summary

| Query | Analysis | Result |
|---:|---|---|
| 1 | Duplicate ID Check | 0 duplicate IDs |
| 2 | Data Quality Validation | 0 missing values and 0 invalid numeric values |
| 3 | Overall KPIs | 8,680 records, 7,865 restaurant names, 9 cities |
| 4 | Top Restaurant Names | La Pino'Z Pizza has 13 records |
| 5 | Restaurant Listed-Price Analysis | Oven Story Pizza has ₹5,400 |
| 6 | City Performance | Mumbai has the highest listed-price total |
| 7 | City Contribution | Mumbai contributes 16.63% |
| 8 | Food Category Classification | Main Course (Indian) is the largest category |
| 9 | Popular Food Types | Indian has 389 records |
| 10 | Food-Type Performance | Indian rating: 3.54; delivery: 55.52 min |
| 11 | Rating Segmentation | Low category has 3,521 records |
| 12 | Delivery Segmentation | Slow category has 6,119 records |
| 13 | Delivery vs Rating | Fast rating: 4.12; Slow rating: 3.61 |
| 14 | Names with at Least 10 Records | 4 restaurant names |
| 15 | Price Above Average | 3,050 records above ₹348.44 |
| 16 | Above-Average Rating | 4,309 restaurant names above 3.66 |
| 17 | Restaurant CTE | Metrics calculated for 7,865 restaurant names |
| 18 | Rank Restaurants by City | Restaurant names ranked by listed-price total |
| 19 | Top 3 Restaurants per City | Up to 3 names returned for each city |
| 20 | Restaurant Share | La Pino'Z Pizza has 0.15% listing-record share |
| 21 | Restaurant Segmentation | 4 segments created using listing count and rating |

## 16. Business Recommendations

### Overall Reporting
1. Develop a dashboard to monitor listing coverage, listed-price metrics, ratings, and delivery-time characteristics.
2. Keep listing metrics separate from transaction metrics in business reporting.
3. Establish regular data-quality checks for IDs, prices, ratings, delivery times, and category labels.

### Restaurant Performance
1. Analyze restaurant names together with city to distinguish brand-level and location-level patterns.
2. Review low-rated listings to identify potential customer-experience improvement areas.
3. Use highly rated listings as benchmarks for further investigation.

### City Performance
1. Investigate Mumbai's high listed-price contribution and the effect of its listing mix.
2. Review Kolkata's longer average delivery time by area and restaurant.
3. Examine Ahmedabad's shorter average delivery time for potentially useful operational practices.

### Food Categories
1. Focus further analysis on Main Course (Indian) and Main Course (Global), the two largest categories.
2. Standardize combined food-type labels to reduce classification ambiguity.
3. Review the Other category and refine the category-mapping rules.

### Ratings & Delivery
1. Investigate the Low rating category, which represents 40.56% of records.
2. Compare ratings with review counts after confirming the meaning of `Total_Ratings`.
3. Obtain actual delivery timestamps before assessing delivery SLAs or operational performance.

##  Overall Business Insights

1. **Restaurant coverage:** The dataset contains 8,680 records across 9 cities and 7,865 distinct restaurant names.
2. **City contribution:** Mumbai has the highest summed listed-price value at ₹5,02,876, representing 16.63%.
3. **City delivery pattern:** Kolkata has the highest listing count at 1,346 records and the longest average delivery time at 67.81 minutes.
4. **Food category distribution:** Main Course (Indian) represents 40.70% of records and 42.27% of the summed listed-price value.
5. **Customer ratings:** The overall average rating is 3.66, while the Low rating category accounts for 40.56% of records.
6. **Delivery-time pattern:** 70.50% of records fall into the Slow category. Fast-category records have a higher average rating than Slow-category records, but this association does not establish causation.

## Conclusion

This project analyzed Swiggy restaurant listing data using PostgreSQL and demonstrated practical SQL skills in data validation, transformation, aggregation, ranking, and segmentation.

The dataset passed the basic quality checks, with no missing values, duplicate IDs, exact duplicate rows, invalid ratings, negative prices, or non-positive delivery times.

The analysis identified Mumbai as the city with the highest listed-price contribution, Kolkata as the city with the highest listing count and longest average delivery time, and Main Course (Indian) as the largest food category.

The project also highlighted that a large proportion of records fall into the Slow delivery category and that rating patterns vary across delivery-time groups.

The primary limitation is that the dataset contains restaurant listing records rather than verified order transactions. Therefore, the results should not be interpreted as actual order volume, revenue, revenue growth, average order value, or customer market share.


## 20. SQL Skills Demonstrated

- Data Cleaning & Validation
- Exploratory Data Analysis
- SQL Aggregations
- `CASE WHEN`
- `GROUP BY` and `HAVING`
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- `ROW_NUMBER()` and `DENSE_RANK()`
- Percentage Contribution Analysis
- Restaurant Listing Segmentation
- Business Insights & Recommendations

---
