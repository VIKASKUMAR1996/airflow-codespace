# Sales Requirements

## Scenario 1: E-Commerce Sales Dashboard

### Objective

Convert sales database and business requirements into a Power BI semantic model with KPIs, dimensions, hierarchies, and governed business metrics.

---

# Source Systems

## PostgreSQL Database

### customers

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    created_at DATE
);
```

### sales

```sql
CREATE TABLE sales (
    sales_id INT PRIMARY KEY,
    customer_id INT,
    product_name VARCHAR(100),
    amount DECIMAL(10,2),
    sale_date DATE,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
);
```

---

# Business Requirements

The dashboard should answer the following questions:

1. What is total revenue?
2. How many orders were placed?
3. How many customers purchased products?
4. What is the average order value?
5. Which customers generate the most revenue?
6. What are monthly revenue trends?
7. What is customer retention performance?
8. Which products contribute the most revenue?

---

# Semantic Modeling Requirements

## Fact Tables

### FactSales

#### Purpose

Store transactional sales data for analytical reporting.

#### Grain

One row per sales transaction.

#### Source

sales

#### Columns

```text
SalesID
CustomerID
ProductName
SalesAmount
SaleDate
DateKey
```

#### Source Mapping

```text
sales.sales_id        -> SalesID
sales.customer_id     -> CustomerID
sales.product_name    -> ProductName
sales.amount          -> SalesAmount
sales.sale_date       -> SaleDate
```

---

## Dimension Tables

### DimCustomer

#### Purpose

Provide customer attributes for filtering and segmentation.

#### Source

customers

#### Columns

```text
CustomerID
CustomerName
Email
CustomerCreatedDate
CustomerAgeDays
CustomerSegment
```

#### Transformations

##### CustomerAgeDays

```sql
CURRENT_DATE - created_at
```

##### CustomerSegment

```text
New Customer      : Customer Age < 90 Days
Growing Customer  : Customer Age Between 90 and 365 Days
Loyal Customer    : Customer Age > 365 Days
```

---

### DimDate

#### Purpose

Standardized calendar dimension.

#### Source

Generated from sales.sale_date

#### Columns

```text
DateKey
Date
Year
Quarter
Month
MonthName
WeekNumber
Day
```

#### Sample Hierarchy

```text
Year
 └─ Quarter
      └─ Month
           └─ Day
```

---

### DimProduct

#### Purpose

Product analysis and drill-down reporting.

#### Source

Distinct Product Names from Sales.

#### Columns

```text
ProductKey
ProductName
ProductCategory
```

#### Transformation

```sql
SELECT DISTINCT product_name
FROM sales;
```

#### Business Rule

Initially all products will have category = "Unclassified".

Business users may classify products later into:

```text
Electronics
Clothing
Home
Accessories
Other
```

---

# Derived Analytical Tables

## CustomerSalesSummary

### Purpose

Customer-level aggregation for customer analytics.

### Grain

One row per customer.

### Columns

```text
CustomerID
CustomerName
TotalRevenue
TotalOrders
LastPurchaseDate
AverageOrderValue
```

### Transformation

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders,
    SUM*amount) AS total_revenue,
    MAX(*ale_date) AS last_purchase_date,
 *  AVG(amount) AS average_order_val*e
FROM sales
GROUP BY customer_id;*```

---

## MonthlySalesSummary

*## Purpose

Monthly trend reportin*.

### Grain

One row per Year-Mon*h.

### Columns

```text
Year
Mont*
Revenue
OrderCount
CustomerCount
*``

### Transformation

```sql
SEL*CT
    EXTRACT(YEAR FROM sale_date* AS year,
    EXTRACT(MONTH FROM s*le_date) AS month,
    SUM(amount)*AS revenue,
    COUNT(*) AS order_*ount,
    COUNT(DISTINCT customer_*d) AS customer_count
FROM sales
GR*UP BY 1,2;
```

---

# Relationshi*s

## Customer Relationship

```te*t
FactSales.CustomerID
    ->
DimC*stomer.CustomerID
```

Cardinality*

```text
Many-to-One
```

---

##*Date Relationship

```text
FactSal*s.DateKey
    ->
DimDate.DateKey
`*`

Cardinality:

```text
Many-to-O*e
```

---

## Product Relationshi*

```text
FactSales.ProductName
  * ->
DimProduct.ProductName
```

Ca*dinality:

```text
Many-to-One
```*
---

# KPI Definitions

## Revenu*

### Business Definition

Total s*les generated.

### Formula

```te*t
SUM(FactSales.SalesAmount)
```

*## Aggregation

```text
SUM
```

-*-

## Total Orders

### Business D*finition

Total number of sales tr*nsactions.

### Formula

```text
C*UNT(FactSales.SalesID)
```

---

#* Distinct Customers

### Business *efinition

Customers who placed at*least one order.

### Formula

```*ext
DISTINCTCOUNT(FactSales.Custom*rID)
```

---

## Average Order Va*ue (AOV)

### Business Definition
*Average revenue per order.

### Fo*mula

```text
Revenue / Total Orde*s
```

---

## Revenue Per Custome*

### Business Definition

Average*revenue generated by each customer*

### Formula

```text
Revenue / D*stinct Customers
```

---

## Cust*mer Lifetime Value

### Business D*finition

Total revenue generated *y a customer.

### Formula

```tex*
SUM(SalesAmount)
Grouped By Custo*er
```

---

## Customer Retention*Rate

### Business Definition

Per*entage of customers who purchased *n both the current and previous mo*th.

### Formula Logic

```text
Cu*tomers purchasing in current month*AND
Customers purchasing in previo*s month
--------------------------*----------------------
Customers p*rchasing in previous month
```

##* Status

Requires historical trans*ction analysis.

---

# Business L*gic

## Revenue Calculation

```te*t
Revenue = Sales Amount
```

### *alidation

Revenue cannot be negat*ve.

---

## Customer Classificati*n

```text
Customer Age < 90 Days
*   -> New Customer

Customer Age B*tween 90 and 365 Days
    -> Growi*g Customer

Customer Age > 365 Day*
    -> Loyal Customer
```

---

#* Product Classification

```text
A*l Products
    -> Unclassified
```*
Until official product hierarchy *s provided.

---

# Hierarchies

#* Date Hierarchy

```text
Year
 └─ *uarter
      └─ Month
           └* Day
```

---

## Customer Hierarc*y

```text
Customer Segment
 └─ Cu*tomer Name
```

---

## Product Hi*rarchy

```text
Product Category
 *─ Product Name
```

---

# Data Qu*lity Rules

## Mandatory Rules

``*text
SalesAmount cannot be negative.

CustomerID must exist in Customers table.

SaleDate cannot be NULL.

ProductName cannot be blank.

Duplicate SalesID is not allowed.

Email should be unique when available.
```

---

# Validation Requirements

## Semantic Validation

- Every measure must reference a valid column.
- Every KPI must have a business definition.
- Relationship keys must exist.
- No orphan customer records.
- No circular measure dependencies.
- Every hierarchy level must be valid.

---

# New Tables Summary

## Fact Tables

```text
1. FactSales
```

## Dimension Tables

```text
2. DimCustomer
3. DimDate
4. DimProduct
```

## Derived Analytical Tables

```text
5. CustomerSalesSummary
6. MonthlySalesSummary
```

---

# Transformation Summary

## Total New Tables

```text
6
```

## Total Fact Tables

```text
1
```

## Total Dimension Tables

```text
3
```

## Total Aggregate Tables

```text
2
```

## Transformations Required

```text
1. Customer Age Calculation
2. Customer Segmentation
3. Date Dimension Generation
4. Product Dimension Extraction
5. Customer Revenue Aggregation
6. Monthly Revenue Aggregation
7. Customer Retention Calculation
```

---

# Expected Semantic Model Outputs

```text
semantic_model_graph.json
metric_definitions.json
measure_catalog.json
hierarchy_catalog.json
calculation_dependency_graph.json
semantic_validation_report.json
```

# Acceptance Criteria

- All KPIs are traceable to source columns.
- All tables have defined grain.
- All relationships are validated.
- All transformations are documented.
- Dashboard metrics match source data.
- Power BI semantic model can be generated without manual intervention.