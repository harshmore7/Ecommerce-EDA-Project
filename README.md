# 📊 E-Commerce Sales Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on a real-world e-commerce dataset to uncover sales patterns, customer behavior, and revenue trends.
The goal is to transform raw transactional data into **actionable business insights** using Python data analysis and visualization techniques.

---

## 📂 Dataset

* **Source:** Online Retail Dataset (Ulrik Thyge Pedersen via Kaggle) url(https://www.kaggle.com/datasets/ulrikthygepedersen/online-retail-dataset)
* **Records:** 541,909 transactions
* **Features:** 8 columns including product, customer, pricing, and time details

## 📸 Visual Highlights

### Total Transaction Value Distribution
![TotalPrice](screenshots/totalprice_distribution.png)

### Monthly Revenue Trend
![Monthly Sales](screenshots/monthly_sales.png)

### Revenue by Country
![Country Revenue](screenshots/revenue_by_country.png)



### Key Columns

* `InvoiceNo` – Invoice number
* `Description` – Product description
* `Quantity` – Number of units purchased
* `UnitPrice` – Price per unit
* `InvoiceDate` – Date of transaction
* `CustomerID` – Unique customer identifier
* `Country` – Customer country

---

## 🛠️ Tools & Technologies

* **Python**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Seaborn**
* **Jupyter Notebook**

---

## 🔍 Project Workflow

### 1️⃣ Data Understanding

* Inspected data structure, data types, and size
* Identified missing values and data quality issues

### 2️⃣ Data Cleaning

* Removed rows with missing `CustomerID`
* Excluded cancelled orders (negative quantities)
* Removed invalid prices
* Converted `InvoiceDate` to datetime format
* Created a new feature: `TotalPrice`

### 3️⃣ Univariate Analysis

* Distribution of Quantity, UnitPrice, and TotalPrice
* Top countries by number of orders
* Best-selling products by quantity

### 4️⃣ Multivariate Analysis

* Revenue by country
* Quantity vs UnitPrice relationship
* Monthly revenue trend analysis
* Correlation analysis between numerical features

---

## 📈 Key Insights

* The **United Kingdom** is the dominant market in terms of both order volume and revenue.
* Revenue distribution is **highly right-skewed**, with most transactions being low value.
* Sales volume (Quantity) has a stronger impact on revenue than UnitPrice.
* A small number of products contribute disproportionately to total sales (Pareto principle).
* Monthly revenue trends show **seasonality**, likely influenced by holidays and promotions.

---

## 📝 Executive Summary

* Analyzed over **500,000 e-commerce transactions** to understand sales and customer behavior.
* Cleaned and prepared raw retail data for meaningful analysis.
* Identified market dominance, revenue drivers, and seasonal trends.
* Demonstrated the ability to extract business insights using EDA techniques.

---

## 📌 How to Run This Project

```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Open:

```
EDA_Ecommerce.ipynb
```

---

## 🚀 Future Improvements

* Customer segmentation (RFM Analysis)
* Sales forecasting using time series models
* Product recommendation analysis

---

## 👨‍💻 Author

**Harsh More**
M.Sc. Computer Science Student
Aspiring Data Scientist / Software Engineer

GitHub: [https://github.com/harshmore7](https://github.com/harshmore7)
LinkedIn: [https://www.linkedin.com/in/harshvmore](https://www.linkedin.com/in/harshvmore)

