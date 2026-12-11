# 🛒 Retail Sales Analytics Using Databricks and Medallion Architecture

## 📌 Project Overview

Retail Sales Analytics is a data engineering and analytics project developed using **Databricks and PySpark**. The project demonstrates how raw retail sales data can be generated, processed, cleaned, transformed, and analyzed using the **Medallion Architecture (Bronze, Silver, and Gold layers)**.

The processed data is used to generate meaningful business insights through a Retail Sales Performance Dashboard.

## 🎯 Project Objectives

- Build a retail sales data processing workflow using Databricks.
- Implement Medallion Architecture for structured data processing.
- Generate and analyze retail sales data using PySpark.
- Clean and transform raw data.
- Calculate net sales after applying discounts.
- Analyze sales performance by category, region, and month.
- Create a dashboard to visualize key business metrics.

## 🏗️ Project Architecture – Medallion Architecture

The project follows three layers of Medallion Architecture:

### 1. Bronze Layer – Raw Data
- Generated 1,000 sample retail order records.
- Included order ID, date, region, category, product, quantity, unit price, discount, and order status.
- Stored raw data as a Delta table named `retail_bronze`.

### 2. Silver Layer – Cleaned Data
- Removed extra spaces from text columns.
- Converted columns into appropriate data types.
- Removed duplicate Order IDs.
- Performed data-quality checks to identify invalid and missing records.
- Stored cleaned data as `retail_silver`.

### 3. Gold Layer – Business Analytics
- Calculated net sales after discounts.
- Filtered completed orders for realized sales analysis.
- Created aggregated datasets for:
  - Category-wise sales.
  - Region-wise sales.
  - Monthly sales trends.
- Stored the results in Delta tables:
  - `retail_gold_category`
  - `retail_gold_region`
  - `retail_gold_monthly`

## 🧮 Sales Calculation

Net Sales is calculated using:

`Net Sales = Quantity × Unit Price × (1 - Discount Percentage / 100)`

Only completed orders are included in the realized sales aggregations.

## 🛠️ Technologies Used

- **Databricks:** Data processing and notebook environment.
- **Python:** Programming language.
- **PySpark:** Distributed data processing and transformations.
- **Apache Spark:** Data processing engine.
- **Delta Lake:** Storage format for Bronze, Silver, and Gold tables.
- **Databricks Dashboards:** Data visualization and reporting.
- **Jupyter Notebook:** Notebook export format.

## 📊 Dashboard – Retail Sales Performance

The dashboard presents important retail business metrics and visualizations.

### Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | 14.64M |
| Completed Order Count | 597 |
| Units Sold | 1.86K |

### Dashboard Visualizations

1. **Monthly Revenue Trend:** Shows revenue movement across the months of 2025.
2. **Category-wise Revenue:** Compares revenue across Books, Electronics, Fashion, Furniture, and Home Appliances.
3. **Region-wise Revenue:** Compares sales performance across Central, East, North, South, and West regions.

### Dashboard Preview

The complete dashboard is available in the `Dashboard` folder as a PDF file.

## 📁 Project Structure

```text
Retail-Sales-Analytics/
│
├── Dashboard/
│   └── Retail_Sales_Performance_Dashboard.pdf
│
├── Notebooks/
│   └── Retail_Sales_Analytics.ipynb
│
└── README.md
```

## 🚀 How to Explore the Project

1. Clone this repository:

   ```bash
   git clone https://github.com/anirudhrasingh26/Retail-Sales-Analytics.git
   ```

2. Open the `Notebooks` folder.
3. Open the `.ipynb` notebook to explore the PySpark implementation.
4. Import the notebook into Databricks to execute it in a configured Spark environment.
5. Open the `Dashboard` folder to view the Retail Sales Performance Dashboard PDF.

**Note:** The notebook generates sample retail sales data programmatically. The dashboard metrics represent the output of this project.

## 💡 Business Value

This project demonstrates how retail sales data can be transformed into useful business information. It helps analyze revenue trends, compare regional performance, identify high-performing product categories, and monitor completed orders and units sold.

## 👨‍💻 Author

**Anirudhra Pratap Singh Chauhan**

GitHub: [anirudhrasingh26](https://github.com/anirudhrasingh26)

Project Repository: [Retail Sales Analytics](https://github.com/anirudhrasingh26/Retail-Sales-Analytics)

---

⭐ If you find this project useful, feel free to star the repository!
