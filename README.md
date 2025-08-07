# SQL‑Relational‑Sales‑Data‑Insights

**Project Title:** SQL Relational Sales Data Insights

### Overview  
This project uses structured SQL queries to explore, analyze, and derive business insights from a relational dataset containing sales, profit, marketing, and location details. Built on fact and dimension tables, the SQL scripts include advanced techniques like aggregations, window functions, stored procedures, roll-ups, and conditional logic.

### Dataset Structure  
- **FactTable**: Transactional data covering metrics like Sales, Profit, COGS, Total Expenses, Marketing Spend, Inventory, Budget Profit/Cogs/Margin, and product identifier (`ProductID`).  
- **ProductTable**: Product metadata including `ProductID`, `ProductType`, `ProductName`, and category/type.  
- **LocationTable**: Location-related information such as `AreaCode`, `State`, `Market`, and `MarketSize`.

### Project Objectives  
The repository demonstrates how to answer real-world business questions using SQL, such as:
- State count and ordering  
- Product segmentation (e.g., 'coffee' vs. 'regular')  
- Marketing spend and performance measurement for specific products  
- Profit, sales, and budget analysis by customer, product, and territory  
- Advanced reporting using roll-ups, ranking, unions, and conditional logic  
- Creation of stored procedures and user-defined functions for scalable querying

### File Structure  
- `adventureworks_queries_project.sql` – Consolidated SQL script containing both the problem statements (as comments) and their corresponding queries.  
- `README.md` – Project documentation and setup guide.

### Setup Instructions  
1. Clone the repo:  
   ```bash
   git clone https://github.com/sakshamm0507/SQL-Relational-Sales-Data-Insights.git
