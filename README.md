<h1 align="center">☕ Monday Coffee Expansion SQL Project</h1>

<p align="center">
  <alt="Monday Coffee Logo" width="400"/>
</p>

![Company Logo](https://github.com/najirh/Monday-Coffee-Expansion-Project-P8/blob/main/1.png)
## Objective

The goal of this project is to analyze the sales data of **Monday Coffee**, a company that has been selling its products online since January 2023, and to recommend the **top three major cities in India** for opening new coffee shop locations based on consumer demand, revenue, rental economics, and sales performance.

## Database Schema & Import Order

Import the CSV files in this exact order to satisfy foreign-key constraints:

1. `city`
2. `products`
3. `customers`
4. `sales`

- **Tables:** `city`, `customers`, `products`, `sales`
- **SQL Dialect:** PostgreSQL

```sql
-- Drop tables if they already exist
DROP TABLE IF EXISTS sales;
DROP TABLE IF EXISTS sales;
DROP TABLE IF EXISTS customers;
DROP TABLE IF EXISTS products;
DROP TABLE IF EXISTS city;

CREATE TABLE city (
    city_id INT PRIMARY KEY,
    city_name VARCHAR(15),
    population BIGINT,
    estimated_rent FLOAT,
    city_rank INT
);

CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(25),
    city_id INT,
    CONSTRAINT fk_city FOREIGN KEY (city_id) REFERENCES city(city_id)
);

CREATE TABLE products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(35),
    price FLOAT
);

CREATE TABLE sales (
    sale_id INT PRIMARY KEY,
    sale_date DATE,
    product_id INT,
    customer_id INT,
    total FLOAT,
    rating INT,
    CONSTRAINT fk_products FOREIGN KEY (product_id) REFERENCES products(product_id),
    CONSTRAINT fk_customers FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```
Key Questions & SQL Queries
1. Coffee Consumers Count
How many people in each city are estimated to consume coffee, given that 25% of the population does?
```sql
SELECT
    city_name,
    ROUND((population * 0.25) / 1000000, 2) AS coffee_consumers_in_millions,
    city_rank
FROM city
ORDER BY coffee_consumers_in_millions DESC;
```
2. Total Revenue from Coffee Sales (Q4 2023)
What is the total revenue generated from coffee sales across all cities in the last quarter of 2023?
```sql
SELECT
    ci.city_name,
    SUM(s.total) AS total_revenue
FROM sales AS s
JOIN customers AS c ON s.customer_id = c.customer_id
JOIN city AS ci ON ci.city_id = c.city_id
WHERE EXTRACT(YEAR FROM s.sale_date) = 2023
  AND EXTRACT(QUARTER FROM s.sale_date) = 4
GROUP BY ci.city_name
ORDER BY total_revenue DESC;
```
3. Sales Count for Each Product
How many units of each coffee product have been sold?
```sql
SELECT
    p.product_name,
    COUNT(s.product_id) AS coffee_sold
FROM sales AS s
LEFT JOIN products AS p ON p.product_id = s.product_id
GROUP BY p.product_name
ORDER BY coffee_sold DESC;
```
4. Average Sales Amount per City
What is the average sales amount per customer in each city?
```sql
SELECT
    ci.city_name,
    c.customer_name,
    ROUND(AVG(s.total)::numeric, 1) AS average_sales
FROM sales AS s
LEFT JOIN customers AS c ON s.customer_id = c.customer_id
LEFT JOIN city AS ci ON c.city_id = ci.city_id
GROUP BY ci.city_name, c.customer_name
ORDER BY average_sales DESC;
```
5. City Population and Coffee Consumers
Provide a list of cities along with their populations, estimated coffee consumers, and active unique customers.
```sql
WITH city_table AS (
    SELECT
        city_name,
        ROUND((population * 0.25) / 1000000, 2) AS coffee_consumers
    FROM city
),
customers_table AS (
    SELECT
        ci.city_name,
        COUNT(DISTINCT c.customer_id) AS unique_cx
    FROM sales AS s
    JOIN customers AS c ON c.customer_id = s.customer_id
    JOIN city AS ci ON ci.city_id = c.city_id
    GROUP BY ci.city_name
)
SELECT
    customers_table.city_name,
    city_table.coffee_consumers AS coffee_consumer_in_millions,
    customers_table.unique_cx
FROM city_table
JOIN customers_table ON city_table.city_name = customers_table.city_name
ORDER BY coffee_consumer_in_millions DESC;
```
6. Top Selling Products by City
What are the top 3 selling products in each city based on sales volume?
```sql
WITH ranked_products AS (
    SELECT
        ci.city_name,
        p.product_name,
        COUNT(s.sale_id) AS sales_volume,
        DENSE_RANK() OVER (
            PARTITION BY ci.city_name
            ORDER BY COUNT(s.sale_id) DESC
        ) AS rnk
    FROM sales AS s
    JOIN products AS p ON s.product_id = p.product_id
    JOIN customers AS c ON s.customer_id = c.customer_id
    JOIN city AS ci ON c.city_id = ci.city_id
    GROUP BY ci.city_name, p.product_name
)
SELECT
    city_name,
    product_name,
    sales_volume
FROM ranked_products
WHERE rnk <= 3
ORDER BY city_name, sales_volume DESC, product_name;
```
7. Customer Segmentation by City
How many unique customers are there in each city who have purchased coffee products?
```sql
SELECT
    ci.city_name,
    COUNT(DISTINCT c.customer_name) AS unique_customers
FROM city AS ci
LEFT JOIN customers AS c ON ci.city_id = c.city_id
GROUP BY ci.city_name
ORDER BY unique_customers DESC;
```
8. Average Sale vs Rent
Find each city and their average sale per customer and average rent per customer.
```sql
WITH city_table AS (
    SELECT
        ci.city_name,
        SUM(s.total) AS total_revenue,
        COUNT(DISTINCT s.customer_id) AS total_cx,
        ROUND(
            SUM(s.total)::numeric / COUNT(DISTINCT s.customer_id)::numeric,
            2
        ) AS avg_sale_pr_cx
    FROM sales AS s
    JOIN customers AS c ON s.customer_id = c.customer_id
    JOIN city AS ci ON ci.city_id = c.city_id
    GROUP BY ci.city_name
),
city_rent AS (
    SELECT
        city_name,
        estimated_rent
    FROM city
)
SELECT
    cr.city_name,
    cr.estimated_rent,
    ct.total_cx,
    ct.avg_sale_pr_cx,
    ROUND(cr.estimated_rent::numeric / ct.total_cx::numeric, 2) AS avg_rent_per_cx
FROM city_rent AS cr
JOIN city_table AS ct ON cr.city_name = ct.city_name
ORDER BY ct.avg_sale_pr_cx DESC;
```
9. Monthly Sales Growth
Sales growth rate: Calculate the percentage growth (or decline) in sales over different time periods (monthly).
```sql
WITH monthly_sales AS (
    SELECT
        ci.city_name,
        EXTRACT(MONTH FROM s.sale_date) AS month,
        EXTRACT(YEAR FROM s.sale_date) AS year,
        SUM(s.total) AS total_sale
    FROM sales AS s
    JOIN customers AS c ON c.customer_id = s.customer_id
    JOIN city AS ci ON ci.city_id = c.city_id
    GROUP BY ci.city_name, year, month
),
growth_ratio AS (
    SELECT
        city_name,
        month,
        year,
        total_sale AS cr_month_sale,
        LAG(total_sale, 1) OVER (
            PARTITION BY city_name
            ORDER BY year, month
        ) AS last_month_sale
    FROM monthly_sales
)
SELECT
    city_name,
    month,
    year,
    cr_month_sale,
    last_month_sale,
    ROUND(
        (cr_month_sale - last_month_sale)::numeric / last_month_sale::numeric * 100,
        2
    ) AS growth_ratio
FROM growth_ratio
WHERE last_month_sale IS NOT NULL
ORDER BY city_name, year, month;
```
10. Market Potential Analysis
Identify top 3 cities based on highest sales, return city name, total sale, total rent, total customers, and estimated coffee consumers.
```sql
WITH city_table AS (
    SELECT
        ci.city_name,
        SUM(s.total) AS total_revenue,
        COUNT(DISTINCT s.customer_id) AS total_cx,
        ROUND(
            SUM(s.total)::numeric / COUNT(DISTINCT s.customer_id)::numeric,
            2
        ) AS avg_sale_pr_cx
    FROM sales AS s
    JOIN customers AS c ON s.customer_id = c.customer_id
    JOIN city AS ci ON ci.city_id = c.city_id
    GROUP BY ci.city_name
),
city_rent AS (
    SELECT
        city_name,
        estimated_rent,
        ROUND((population * 0.25) / 1000000, 3) AS estimated_coffee_consumer_in_millions
    FROM city
)
SELECT
    cr.city_name,
    ct.total_revenue,
    cr.estimated_rent AS total_rent,
    ct.total_cx,
    cr.estimated_coffee_consumer_in_millions,
    ct.avg_sale_pr_cx,
    ROUND(cr.estimated_rent::numeric / ct.total_cx::numeric, 2) AS avg_rent_per_cx
FROM city_rent AS cr
JOIN city_table AS ct ON cr.city_name = ct.city_name
ORDER BY ct.total_revenue DESC;
```
## Recommendations

After analyzing the data, the recommended top three cities for new store openings are:

| Priority | City | Key Highlights |
| :--- | :--- | :--- |
| 1 | **Pune** | Average rent per customer is very low, highest total revenue, and average sales per customer is also high. |
| 2 | **Delhi** | Highest estimated coffee consumers at 7.7 million, 68 total customers, and average rent per customer is 330 (still under 500). |
| 3 | **Jaipur** | Highest number of customers (69), average rent per customer is very low at 156, and average sales per customer is strong at 11.6k. |
