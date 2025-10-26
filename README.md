# 🌍 Foretoken Data Engineering Assessment

> Design and implement a small database system for an international e-commerce platform that connects service providers, merchants, and creators.
> 
> Your goal is to design a UML or ER diagram, create and populate the corresponding SQL database, and answer analytical queries that simulate real business use cases.

----------

## 🚀 Quick Start

### Open in Colab (recommended)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/aeturrell/coding-for-economists/blob/main/data-databases.ipynb#scrollTo=84e0f356)

1.  Click the badge above $\to$ **File $\to$ Save a copy in Drive**
    
2.  Run the setup cells in the notebook. This will:
    
    -   Import necessary Python libraries (`sqlite3`, `pandas`).
        
    -   Create a local SQL database for your schema (using SQLite).
        
3.  Design the schema, write `CREATE TABLE` statements, and insert sample data directly using SQL cells.
    
4.  Write the analytical queries and display their results as Pandas DataFrames.
    
5.  Answer the reflection questions in a Markdown cell at the end of the notebook.
    
6.  Once finished, export:
    
    -   Your **diagram file** (e.g., `diagram.png` or `diagram.pdf`)
        
    -   Your completed **Colab Notebook** (e.g., `ecommerce_assessment.ipynb`)
        
7.  Upload all files as a zipped folder named `submission_<yourname>.zip`.
    

----------


## 🧠 Business Scenario

You are designing the internal data system for **E-Commerce**, a global e-commerce platform that works with **service providers (SPs)**, **merchants**, and **creators**. This system must track all entities and their financial/performance data, supporting both transactional operations (like sales and payouts) and analytical reporting (like performance dashboards).

**Entities and Attributes:**

1.  **`ServiceProvider` (SP):** This is the top-level partner entity.
    
    -   Each `ServiceProvider` is uniquely identified by `partner_id`.
        
    -   Records `partner_name`, `contact_email`, and `region` (which must be one of 'NA', 'SEA, 'CN').
        
    -   Each SP has a `tier` ('Premium', 'Standard') which affects their support level.
        
2.  **`Merchant`:** These are the e-commerce storefronts managed by SPs.
    
    -   Each `Merchant` is uniquely identified by `merchant_id`.
        
    -   Records `merchant_name`, `country_code` (e.g., 'US', 'GB', 'JP'), and `contact_info`.
        
    -   A `Merchant` has a `status` which must be one of {'Active', 'Suspended', 'Pending'}.
        
3.  **`Creator`:** These are the influencers and marketers who partner with Merchants.
    
    -   Each `Creator` is uniquely identified by `creator_id`.
        
    -   Records `creator_handle` (their unique social media username), `email`, and a `commission_rate` (a decimal value, e.g., 0.08 for 8%).
        
4.  **`Product`:** Items sold by merchants.
    
    -   Each `Product` is uniquely identified by `product_id`.
        
    -   Records `product_name`, `category` (e.g., 'Electronics', 'Fashion', 'Home'), and `base_price`.
        
5.  **`Campaign`:** Marketing campaigns run by merchants.
    
    -   Each `Campaign` is uniquely identified by `campaign_id`.
        
    -   Records `campaign_name`, `start_date`, `end_date`, and a `budget`.
        
6.  **`CampaignCreator`:** A junction table linking creators to campaigns.
    
    -   Uniquely identified by a composite key (`campaign_id`, `creator_id`).
        
    -   Stores a `promo_code` (e.g., "ALICE15") which must be **globally unique** across the entire table. This code is given to the creator to share.
        
7.  **`Order`:** A customer's purchase transaction.
    
    -   Each `Order` is uniquely identified by `order_id`.
        
    -   Records `customer_id` (can be a text identifier), `order_date` (timestamp), and an `order_status` ('Pending', 'Shipped', 'Completed', 'Refunded').
        
    -   Includes a `promo_code_used` (nullable, text) field, which captures the code entered by the customer.
        
8.  **`OrderItem`:** The individual line items within an order.
    
    -   Each `OrderItem` is uniquely identified by `order_item_id`.
        
    -   Records `order_id` (FK), `product_id` (FK), `quantity`, and `price_per_unit` (the price at the time of sale).
        
9.  **`CreatorPerformance` (Fact Table):** A _summary table_ for analytics, populated daily (e.g., by an ETL process).
    
    -   Uniquely identified by `performance_id`.
        
    -   Records `creator_id` (FK), `date`, `total_gmv` (total GMV attributed to this creator on this day), and `attributed_orders` (total orders attributed).
        
    -   Must have a **composite unique constraint** on (`creator_id`, `date`) to prevent duplicate daily entries.
        
    -   This is the primary table for creator-level analytical queries.
        
10.  **`MerchantPerformance` (Fact Table):** A _summary table_ for merchant health.
    
    -   Uniquely identified by `performance_id`.
        
    -   Records `merchant_id` (FK), `date`, and the daily `account_score` (an integer 0-100).
        
    -   Must have a **composite unique constraint** on (`merchant_id`, `date`).
        

**Relationships and Constraints:**

-   **`SP` $\to$ `Merchant` (1:N):**
    
    -   A `ServiceProvider` manages one or more `Merchants`.
        
    -   A `Merchant` must belong to **exactly one** `ServiceProvider`. The `partner_id` in `Merchant` cannot be null.
        
-   **`Merchant` $\to$ `Creator` (1:N):**
    
    -   A `Merchant` can collaborate with zero or more `Creators`.
        
    -   A `Creator` must belong to **exactly one** `Merchant`. The `merchant_id` in `Creator` cannot be null. This represents their primary "home" merchant.
        
-   **`Merchant` $\to$ `Product` (1:N):**
    
    -   A `Merchant` sells one or more `Products`.
        
    -   A `Product` must be sold by **exactly one** `Merchant`.
        
-   **`Merchant` $\to$ `Campaign` (1:N):**
    
    -   A `Merchant` runs one or more `Campaigns`.
        
    -   A `Campaign` must be run by **exactly one** `Merchant`.
        
-   **`Campaign` $\leftrightarrow$ `Creator` (M:N):**
    
    -   This many-to-many relationship is implemented by the `CampaignCreator` junction table.
        
    -   **Complex Constraint:** A row can only be inserted into `CampaignCreator` if the `Creator`'s `merchant_id` matches the `Campaign`'s `merchant_id`. (A creator can only join campaigns run by their _own_ merchant).
        
-   **`Order` $\to$ `OrderItem` (1:N):**
    
    -   An `Order` consists of one or more `OrderItems`.
        
    -   An `OrderItem` must belong to **exactly one** `Order`.
        
-   **Attribution Logic (Business Rule):**
    
    -   **GMV** is calculated as `SUM(OrderItem.quantity * OrderItem.price_per_unit)`.
        
    -   GMV from an `Order` is attributed to a `Creator` if:
        
        1.  The `Order.order_status` is 'Shipped' or 'Completed'.
            
        2.  The `Order.promo_code_used` is not null and matches a `promo_code` in the `CampaignCreator` table.
            
    -   The `CreatorPerformance` table's `total_gmv` is the daily sum of all GMV attributed to that creator via this logic.
        
-   **Financial Logic (Business Rule):**
    
    -   A `Creator`'s payout is calculated from their `CreatorPerformance.total_gmv` multiplied by their `Creator.commission_rate`.
        

----------

## 📐 Part 1: Data Modeling (ER or UML Diagram)

Create **one** of the following:

-   an **ER diagram**, **or**
    
-   a **UML class diagram**.
    

Do **not** mix elements from both.

At the top of your document (or as the filename), you must include the line:

> I am creating a XXXXX diagram.

(where `XXXXX` = ER or UML)

### Requirements

1.  Represent all **entities**, **attributes**, and **relationships** described in the _Business Scenario_.
    
2.  Include **primary keys (PK)**, **foreign keys (FK)**, **cardinality** (e.g., 1..1, 0..*), and key constraints (e.g., `NOT NULL`).
    
3.  Capture the implied business rules (e.g., a creator's link to a single merchant, the daily granularity of GMV).
    
4.  Avoid unnecessary or redundant entities.
    
5.  You may add reasonable assumptions if needed—please state them clearly on the diagram or in your notebook.
    

### Tools

Use any of the following (no hand-drawn diagrams):

-   **Draw.io / diagrams.net**: [https://www.diagrams.net/](https://www.diagrams.net/)
    
-   **Lucidchart**: [https://lucid.co/](https://lucid.co/)
    
-   **Graphviz**: [https://graphviz.org/](https://graphviz.org/)
    
-   **PowerPoint** (export as PNG or PDF)
    

Hand-drawn diagrams are not accepted.

Export your final diagram as a PNG or PDF file.

----------

## 💾 Part 2: Database Implementation (Colab SQL Notebook)

You will complete all SQL tasks within the provided Colab notebook.

### Setup (using SQLite)

The notebook will use Python's built-in `sqlite3` library. You can execute SQL directly in notebook cells.

Python

```
import sqlite3
import pandas as pd

# Connect to an in-memory database
conn = sqlite3.connect(':memory:')
# Or, to save to a file:
# conn = sqlite3.connect('ecommerce.db')

# Helper function to run and fetch queries
def run_query(query):
  return pd.read_sql_query(query, conn)

# Helper function to execute statements
def run_statement(statement):
  cursor = conn.cursor()
  cursor.execute(statement)
  conn.commit()

```

### Tasks

1.  **Create Tables (DDL)**
    
    -   Implement your ER/UML design in SQL.
        
    -   Write the `CREATE TABLE` statements with all appropriate primary keys, foreign keys, data types, and `NOT NULL` / `CHECK` constraints.
        
    -   **Hint:** Remember to enable foreign key enforcement in SQLite with `run_statement("PRAGMA foreign_keys = ON;")`.
        
2.  **Insert Sample Data (DML)**
    
    -   Write `INSERT INTO` statements to populate your tables.
        
    -   Add at least **2-3 Service Providers**, **4-5 Merchants**, and **8-10 Creators**.
        
    -   Add at least **14 days** of sample data for `GMV` and `account_score` to allow for week-over-week analysis.
        
    -   Ensure your sample data respects all foreign key relationships.
        
3.  **Write Analytical Queries (SQL)**
    
    -   Write and execute SQL queries to answer the following business questions.
        
    -   Display the result of each query as a Pandas DataFrame in the notebook.
        
    -   **Q1: Weekly GMV per Service Provider**
        
        -   Calculate the total GMV for the last 7 days, grouped by `ServiceProvider`.
            
    -   **Q2: Top 3 Creators per Merchant**
        
        -   Find the top 3 creators (by total GMV) for _each_ merchant.
            
        -   **Hint:** A window function like `ROW_NUMBER()` partitioned by merchant is ideal here.
            
    -   **Q3: Merchants with Score Decline**
        
        -   Identify merchants whose average `account_score` in the last 7 days has dropped by more than 10% compared to the 7 days prior (i.e., days 8-14 ago).
            
        -   **Hint:** You may need Common Table Expressions (CTEs) and a `LAG()` window function or self-join.
            
4.  **Optional Advanced Query (Bonus)**
    
    -   Propose one additional KPI or business question that your schema can answer.
        
    -   Write the SQL query to calculate it and explain briefly why it's valuable.
        

----------

## 🧩 Part 3: Reflection Questions

Answer the following questions briefly (2–5 sentences each) in a Markdown cell at the end of your notebook.

1.  **Scalability:** The GMV and `account_score` tables will grow very large (billions of rows). How would you modify your design or the underlying database technology (beyond SQLite) to handle this scale, specifically to keep the analytical queries (like Q1) fast?
    
2.  **Product Evolution:** The business now wants creators to be able to work with **multiple merchants** through **affiliate campaigns**. How would you extend your schema to support this new many-to-many relationship, and how would you attribute GMV to a specific campaign?
    
3.  **Data Quality:** What is the biggest data quality risk in this schema? (e.g., inconsistent GMV, missing scores). How would you use database constraints (`CHECK`, `UNIQUE`, etc.) or application-level tests to prevent or detect these issues?
    
4.  **Performance:** Look at your "Top 3 Creators" (Q2) query. What specific database **index(es)** would you create to make this query run as fast as possible, and why?
    

----------


## 🧾 Evaluation Metrics

Your submission will be evaluated on the following:

| Category | Description | Weight |
| :--- | :--- | :--- |
| **Schema Design** | Correctness of entities, attributes, relationships, and constraints. | 30% |
| **UML/ER Clarity** | Diagram is clean, readable, follows correct notation, and is not hand-drawn. | 15% |
| **SQL Correctness** | `CREATE TABLE` statements match the diagram. Analytical queries are correct and efficient. | 25% |
| **Modeling Quality** | Good normalization, appropriate data types, clear naming, and partition-friendly design. | 15% |
| **Reflection** | Thoughtful and practical answers to the reflection questions. | 15% |
| **Bonus** | A valuable and correctly-implemented advanced query. | +5% |

----------

## 📦 What’s inside `submission.zip`

Zip your files into a single `submission_<yourname>.zip` file with the following structure:

```
submission/
├─ diagram.pdf
└─ ecommerce_assessment.ipynb

```

_(If you wrote your reflections in a separate file, please include `reflection.md` as well)_

----------


## ⚡ Common Pitfalls

| Issue | Explanation | Fix |
| :--- | :--- | :--- |
| **Missing Foreign Keys** | Breaks relational integrity; data can become orphaned. | Define `FOREIGN KEY` constraints in your `CREATE TABLE` statements. |
| **Redundant Entities** | Over-complicates the schema (e.g., a separate table for `GMV` and `Date`). | Merge daily facts into attributes of the correct entity (e.g., a `DailyMerchantPerformance` table). |
| **Ambiguous Cardinality** | Diagram doesn't clearly show 1:N or M:N, leading to bad joins. | Use standard crow's foot or UML notation (e.g., `1`..`*`) on all relationships. |
| **Inflated GMV in Joins** | A `JOIN` incorrectly duplicates rows, causing `SUM(GMV)` to be wrong. | Be careful with `GROUP BY` and ensure joins are at the correct level of granularity. |
| **Hardcoded Dates** | Queries that use `'2024-10-25'` are not reusable. | Use relative date functions (e.g., `DATE('now', '-7 days')`) for analytical queries. |
| **No Primary Key on Fact Tables** | Daily metric tables (like for GMV) still need a PK. | Use a composite primary key (e.g., `PRIMARY KEY (merchant_id, date)`). |
# foretoken-data-assessment
