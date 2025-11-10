# 🍕 Pizza Sales Analysis using MySQL

### 📘 Project Overview
This project is based on analyzing pizza sales data using **MySQL**.  
It focuses on understanding customer orders, revenue generation, and popular pizzas through SQL queries.  
The dataset simulates transactions from a pizza store (similar to Pizza Hut), and different levels of SQL queries are used — **Basic**, **Intermediate**, and **Advanced** — to extract meaningful insights.

---

### 🎯 Objectives
- To design and manage a relational database for pizza sales.
- To clean and prepare CSV datasets for MySQL import.
- To use SQL queries to analyze:
  - Total orders and revenue
  - Top-selling pizzas
  - Most common pizza size and category
  - Hourly and daily sales trends
  - Category-wise and cumulative revenue growth
- To document the results in a structured report.

---

### 🧰 Tools and Technologies Used
|     Tool / Technology     |              Purpose                |
|---------------------------|-------------------------------------|
| **MySQL / SQL Workbench** | Database creation, query execution  |
| **Microsoft Excel**       | Data cleaning and format fixing     |
| **Python (optional)**     | Quick data preview using pandas     |
| **GitHub**                | Version control and project hosting |

---

### 📂 Datasets Used
The project uses five CSV files and one SQL script:

|   File Name         |                         Description                                 |
|---------------------|---------------------------------------------------------------------|
| `orders.csv`        | Contains order details such as order_id, date, and time             |
| `order_details.csv` | Includes pizza_id and quantity for each order                       |
| `pizzas.csv`        | Contains pizza_id, pizza_type_id, size, and price                   |
| `pizza_types.csv`   | Describes pizza types (name, category)                              |
| `Main.sql`          | All SQL queries for analysis, including table creation and insights |

---

### 🧩 Problems Solved

#### **Basic Queries**
- Retrieve the total number of orders placed.  
- Calculate the total revenue generated from pizza sales.  
- Identify the highest-priced pizza.  
- Identify the most common pizza size ordered.  
- List the top 5 most ordered pizza types along with their quantities.  

#### **Intermediate Queries**
- Find total quantity of each pizza category ordered.  
- Determine order distribution by hour of the day.  
- Find category-wise pizza distribution.  
- Calculate average number of pizzas ordered per day.  
- Determine the top 3 pizzas based on revenue.  

#### **Advanced Queries**
- Calculate the percentage contribution of each pizza type to total revenue.  
- Analyze cumulative revenue generated over time.  
- Determine the top 3 pizzas based on revenue for each category.  

---

### ⚙️ Implementation Steps
1. Create the `pizzahut` database in MySQL.  
2. Create tables (`orders`, `order_details`, `pizzas`, `pizza_types`).  
3. Import all CSV datasets using **MySQL Workbench Import Wizard** or `LOAD DATA INFILE`.  
4. Run the SQL queries from `Main.sql` in order.  
5. Observe and record the query outputs (use screenshots for documentation).  

---

### 📊 Example Insights
Some of the insights generated from the dataset include:
- Total Orders: **21,350**  
- Total Pizzas Ordered: **49,574**  
- Average Pizzas per Order: **2.32**  
- Peak order hours and top revenue-generating pizzas  

*(More visuals and query outputs are available in the project screenshots.)*

---

### 🧠 Key Learnings
- Writing and executing **SQL queries** for real-world business analytics  
- Performing **joins, group by, subqueries, and window functions**  
- Understanding how data can be used for **sales and trend analysis**  
- Building a complete **end-to-end MySQL project** for portfolio or academic submission  

---

### 📁 Project Structure
Pizza-Sales-Analysis/
│
├── datasets/
│ ├── orders.csv
│ ├── order_details.csv
│ ├── pizzas.csv
│ ├── pizza_types.csv
│
├── Main.sql
├── README.md
└── Report/
└── Pizza_Sales_Analysis_Report.pdf
