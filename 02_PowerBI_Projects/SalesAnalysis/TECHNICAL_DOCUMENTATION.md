# Technical Documentation — SalesAnalysis

## 1. Project Overview

SalesAnalysis is a data analytics project designed to analyze sales performance, product performance, profitability, and customer behavior.

The project uses SQL Server for data storage and analysis, and Power BI for data visualization and dashboard development.

## 2. Tools and Technologies

- Microsoft SQL Server Express
- SQL Server Management Studio (SSMS)
- Microsoft Power BI Desktop
- DAX (Data Analysis Expressions)
- GitHub
- Markdown

## 3. Database Structure

The project uses four main tables:

### Customers
- CustomerID
- CustomerName
- Gender
- Email
- City
- CreatedAt

### Products
- ProductID
- ProductName
- Category
- UnitPrice
- CostPrice
- CreatedAt

### Orders
- OrderID
- OrderNumber
- CustomerID
- OrderDate
- OrderStatus
- CreatedAt

### OrderDetails
- OrderDetailID
- OrderID
- ProductID
- Quantity
- UnitPrice
- LineTotal

## 4. Data Model Relationships

The Power BI data model uses these relationships:

- Customers[CustomerID] → Orders[CustomerID] (One-to-Many)
- Orders[OrderID] → OrderDetails[OrderID] (One-to-Many)
- Products[ProductID] → OrderDetails[ProductID] (One-to-Many)

## 5. Key DAX Measures

### Total Revenue
```dax
Total Revenue = SUM(OrderDetails[LineTotal])
```

### Total Orders
```dax
Total Orders = DISTINCTCOUNT(Orders[OrderID])
```

### Total Customers
```dax
Total Customers = DISTINCTCOUNT(Customers[CustomerID])
```

### Total Quantity
```dax
Total Quantity = SUM(OrderDetails[Quantity])
```

### Average Order Value
```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders])
```

### Total Profit
```dax
Total Profit =
SUMX(
    OrderDetails,
    OrderDetails[LineTotal] -
    (OrderDetails[Quantity] * RELATED(Products[CostPrice]))
)
```

### Profit Margin
```dax
Profit Margin =
DIVIDE([Total Profit], [Total Revenue], 0)
```

### Total Cost
```dax
Total Cost =
SUMX(
    OrderDetails,
    OrderDetails[Quantity] *
    RELATED(Products[CostPrice])
)
```

## 6. Dashboard Pages

### Page 1 — Sales Performance Dashboard
- Total Revenue
- Total Orders
- Total Customers
- Total Profit
- Profit Margin
- Monthly Sales Revenue Trend
- Sales by Product Category
- Interactive slicers

### Page 2 — Product Analysis
- Top Products by Revenue
- Top Products by Profit
- Top Products by Quantity Sold
- Revenue and Profit by Category

### Page 3 — Customer Analysis
- Revenue by Customer
- Orders by Customer
- Customer Revenue Contribution

## 7. Key Project Results

| KPI | Result |
|---|---:|
| Total Revenue | Rp64,050,000 |
| Total Orders | 15 |
| Total Customers | 10 |
| Total Profit | Rp13,010,000 |
| Profit Margin | 20.31% |
| Total Quantity | 47 |
| Average Order Value | Rp4,270,000 |

## 8. Technical Skills Demonstrated

- SQL database querying
- Data cleaning and validation
- Table relationships and data modeling
- DAX calculations
- KPI development
- Power BI dashboard design
- Interactive data visualization
- Business data analysis
- Technical documentation

## 9. Project Conclusion

This project demonstrates an end-to-end data analytics workflow, from relational database analysis using SQL Server to interactive reporting and business insights using Power BI.
