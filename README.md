# 🧑‍💼 GlobalTech Customer Management System (Module 8)

## 📌 Overview

This project is part of **Module 8: Data Lookup with Dictionaries & Basic Aggregation**.
It simulates a **customer and project management system** for a fictional company, **GlobalTech Solutions**, using core Python concepts.

The program demonstrates how to use:

* Dictionaries for structured data storage
* Loops and conditionals for processing data
* Aggregation techniques for business insights
* Functions for reusable logic

---

## 🗂️ Project Structure

### 🔹 1. Services Dictionary

Defines available services and hourly rates:

```python
services = {
    "Web Development": 150,
    "Data Analysis": 175,
    "Hardware Troubleshooting": 220,
    "Software Troubleshooting": 200,
    "Technical Support": 95
}
```

---

### 🔹 2. Customer Management

* Stores customer data in dictionaries
* Combines them into a master `customers` dictionary using IDs
* Displays and updates customer information

---

### 🔹 3. Customer Lookup Features

* Retrieve specific customer data
* Handle missing customers safely using `.get()`
* Update customer fields dynamically

---

### 🔹 4. Project Management

Each customer is assigned projects with:

* Project name
* Service type
* Hours worked
* Budget

Projects are stored in a dictionary:

```python
projects = {
    "C001": [...],
    "C002": [...],
}
```

---

### 🔹 5. Cost Calculations

* Calculates project cost using:

  ```
  cost = hourly_rate × hours
  ```
* Uses service rates from the `services` dictionary

---

### 🔹 6. Data Analysis & Aggregation

#### Customer Statistics

* List of customer IDs
* Company names
* Total number of customers

#### Service Usage Analysis

* Counts how many times each service is used

#### Financial Summary

* Total hours worked
* Total project budget
* Average budget
* Highest & lowest project budgets

---

### 🔹 7. Reports Generated

#### 📊 Customer Summary Report

For each customer:

* Number of projects
* Total hours
* Total budget

#### 💰 Budget Analysis

* Total and average budget per customer
* Project count per customer

---

### 🔹 8. Dictionary Comprehensions

Used for:

* Adjusting service rates (+10%)
* Filtering active customers
* Calculating total budgets per customer
* Categorizing services into pricing tiers:

  * **Premium** (≥ 200)
  * **Standard** (100–199)
  * **Basic** (< 100)

---

### 🔹 9. Functions Implemented

#### ✅ `validate_customer(customer_dict)`

* Checks if required fields exist
* Returns `True` or `False`

#### 📊 `analyze_customer_budgets(projects_dict)`

* Returns:

  * Total budget
  * Average budget
  * Project count

#### 🤖 `recommend_services(customer_id, customers, projects, services)`

* Suggests unused services for each customer

---

### 🔹 10. Project Status Tracking

* Assigns statuses:

  * `active`
  * `completed`
  * `pending`
* Counts projects by status

---

## 🛠️ Technologies Used

* **Python (Core Concepts)**

  * Dictionaries
  * Lists
  * Loops
  * Functions
  * Comprehensions

---

## ▶️ How to Run

1. Make sure Python is installed
2. Run the script:

```bash
python your_script_name.py
```

---

## 📊 Example Features Output

* Customer listings
* Project cost calculations
* Financial summaries
* Service usage counts
* Business insights and recommendations

---

## 💡 Key Insights

* Dictionary structures are powerful for managing relational data
* Aggregation helps summarize business performance
* Functions improve code reusability and organization
* Data validation ensures reliability

---

## 🎯 Learning Objectives

This project demonstrates:

* Using dictionaries for real-world data modeling
* Performing lookups and updates efficiently
* Applying aggregation techniques
* Writing reusable functions
* Using dictionary comprehensions for cleaner code

---

## ⚠️ Notes

* All data is **simulated for educational purposes**
* Contact names are fictional or placeholder values

---

## 👤 Author

Student Project – Data Analytics Coursework
