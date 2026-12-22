# Monday Coffee Expansion SQL Project

## Objective
Analyze the online sales data of **Monday Coffee** (operating since January 2023) to recommend the **top three major cities in India** for opening new physical coffee shop locations based on consumer demand, revenue, rental economics, and customer concentration.

## Database Schema & Import Order
Import CSV files in this exact order to satisfy foreign-key constraints:
1. `city`
2. `products`
3. `customers`
4. `sales`

- **Tables:** `city`, `customers`, `products`, `sales`
- **SQL Dialect:** PostgreSQL

## Key Questions & SQL Queries

### 1. Coffee Consumers Count
How many people in each city are estimated to consume coffee, given that 25% of the population does?
```sql
SELECT
    city_name,
    ROUND((population * 0.25) / 1000000, 2) AS coffee_consumers_in_millions,
    city_rank
FROM city
ORDER BY coffee_consumers_in_millions DESC;
