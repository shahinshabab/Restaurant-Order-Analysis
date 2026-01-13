```markdown
# Restaurant Orders Analysis (SQL Project)

A beginner-friendly SQL analysis project using a simple **restaurant database** with two tables:

- `menu_items` → menu catalog (item name, category, price)
- `order_details` → transactional order line items (date, time, item_id)

This project focuses on answering real business questions like:
- What are the most expensive items?
- Which categories have the most items?
- What is the most ordered menu item?
- Which orders generate the highest bills?

---

## Project Structure

```

restaurant-orders-analysis/
│
├── sql/
│   ├── 01_create_schema.sql
│   ├── 02_exploration_queries.sql
│   └── 03_analysis_queries.sql
│
├── screenshots/              # (optional) query outputs or ERD images
│
└── README.md

````

> If you currently have everything in one file, you can still keep it as `restaurant_analysis.sql`.  
> Splitting into 3 files just makes GitHub cleaner.

---

## Database Schema

### 1) `menu_items`
Stores menu information.

| Column        | Type         | Description |
|-------------|--------------|-------------|
| menu_item_id | SMALLINT (PK) | Unique menu item ID |
| item_name    | VARCHAR(45)   | Item name |
| category     | VARCHAR(45)   | Category (Italian, etc.) |
| price        | DECIMAL(5,2)  | Price |

### 2) `order_details`
Stores each ordered item (line item level).

| Column            | Type         | Description |
|------------------|--------------|-------------|
| order_details_id | SMALLINT (PK) | Unique row per ordered item |
| order_id         | SMALLINT      | Order ID |
| order_date       | DATE          | Order date |
| order_time       | TIME          | Order time |
| item_id          | SMALLINT      | References `menu_items.menu_item_id` |

---

## How to Run (MySQL)

1. Open **MySQL Workbench**
2. Copy and run the schema creation script:

```sql
DROP SCHEMA IF EXISTS restaurant_db;
CREATE SCHEMA restaurant_db;
USE restaurant_db;
````

3. Create tables:

```sql
CREATE TABLE order_details (
  order_details_id SMALLINT NOT NULL,
  order_id SMALLINT NOT NULL,
  order_date DATE,
  order_time TIME,
  item_id SMALLINT,
  PRIMARY KEY (order_details_id)
);

CREATE TABLE menu_items (
  menu_item_id SMALLINT NOT NULL,
  item_name VARCHAR(45),
  category VARCHAR(45),
  price DECIMAL(5,2),
  PRIMARY KEY (menu_item_id)
);
```

4. Import data (if you have CSV files)

* MySQL Workbench → **Table Data Import Wizard**
* Import into `menu_items` and `order_details`

---

## SQL Analysis Performed

### Data Exploration (Menu)

* Preview menu items
* Count total items
* Find most expensive items
* Filter Italian dishes and sort by price
* Category summary: count and total price

Example queries:

```sql
SELECT COUNT(menu_item_id) AS count FROM menu_items;
SELECT * FROM menu_items ORDER BY price DESC;
SELECT COUNT(menu_item_id) AS total_italian_dishes 
FROM menu_items 
WHERE category="Italian";
SELECT category, COUNT(menu_item_id), SUM(price) 
FROM menu_items 
GROUP BY category;
```

---

### Order Exploration

* Check order date range and total days
* Find orders with the most items

```sql
SELECT MIN(order_date), MAX(order_date), 
TIMESTAMPDIFF(DAY, MIN(order_date), MAX(order_date)) 
FROM order_details;

SELECT order_id, COUNT(item_id) AS count 
FROM order_details 
GROUP BY order_id 
ORDER BY count DESC;
```

---

### Joining Orders and Menu

To combine order transactions with menu information:

```sql
SELECT * 
FROM menu_items MI
RIGHT JOIN order_details OI 
ON MI.menu_item_id=OI.item_id;
```

---

## Key Insights Queries

### 1) Most Ordered Item

```sql
SELECT item_name AS Most_ordered
FROM menu_items MI
JOIN order_details OD 
ON MI.menu_item_id = OD.item_id
GROUP BY MI.menu_item_id, item_name
ORDER BY COUNT(order_details_id) DESC
LIMIT 1;
```

---

### 2) Highest Bill Amount by Order

```sql
SELECT order_id, SUM(price) AS bill_amount
FROM order_details OD
JOIN menu_items MI 
ON MI.menu_item_id=OD.item_id
GROUP BY order_id
ORDER BY bill_amount DESC;
```

---

### 3) Highest Bill by Order + Category (Top 5)

```sql
SELECT order_id, category, SUM(price) AS bill_amount
FROM order_details OD
JOIN menu_items MI 
ON MI.menu_item_id=OD.item_id
GROUP BY order_id, category
ORDER BY bill_amount DESC 
LIMIT 5;
```

---

### 4) Category-wise Items in a Specific Order (Example: Order 440)

```sql
SELECT category, COUNT(item_id) AS total_items
FROM menu_items MI
LEFT JOIN order_details OD 
ON MI.menu_item_id=OD.item_id
WHERE order_id=440
GROUP BY category;
```

---

## What I Learned

* Designing a schema and creating tables in MySQL
* Using `GROUP BY`, `COUNT`, `SUM`, `MIN`, `MAX` for analysis
* Working with date ranges using `TIMESTAMPDIFF()`
* Joining transactional and master data (`order_details` + `menu_items`)
* Finding top results using `ORDER BY ... DESC` and `LIMIT`

---

## Next Improvements (Optional)

* Add foreign key constraint between `order_details.item_id` and `menu_items.menu_item_id`
* Build more insights:

  * Peak ordering hours
  * Most popular category
  * Revenue by day/week/month
* Visualize results using Power BI / Tableau

---

## Author

**Shahin Shabab P**
(SQL + Data Analytics Learning Project)

> If you like this project, feel free to ⭐ the repo!

```