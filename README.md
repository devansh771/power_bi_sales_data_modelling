
# Sales & Business Operations Data Modelling

A Power BI project focused on transforming multiple raw business datasets into a structured and connected data model using Power Query and Power BI.

---

## 📌 Project Overview

This project focuses on building a structured data model for a sales and business operations environment.

The source data consists of multiple datasets covering different business areas, including sales, customers, products, orders, finance, inventory, logistics and marketing.

The objective was to organise these datasets, transform the raw data and establish relationships between tables to create a reliable foundation for business analysis.

---

## 🎯 Project Objectives

- Explore and understand multiple raw business datasets.
- Clean and transform data using Power Query.
- Identify fact and dimension tables based on business processes and data grain.
- Establish relationships between tables using appropriate cardinality and cross-filter directions.
- Build a structured data model to support consistent business analysis.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Data modelling and relationship management.
- **Power Query** – Data cleaning and transformation.

---

## 📂 Dataset

The project uses a source Excel workbook containing multiple worksheets representing different business functions.

### Business Areas Covered

| Business Area | Dataset Examples |
|---|---|
| Sales & Orders | Orders, Order Line Items |
| Customers | Customer Master, Customer Contacts, Addresses |
| Products | Products, Subcategories |
| Finance | Invoices, Invoice Lines, Payments |
| Logistics | Shipments |
| Inventory | Inventory |
| Marketing | Campaign Log, Campaign SKUs |
| Business Operations | Regions, Sales Targets, Exchange Rates |


---

## ⚙️ Project Workflow

### 1. Data Understanding

- Explored the available datasets and their structures.
- Identified key columns and business entities.
- Understood how different tables connect to business processes.

### 2. Data Cleaning & Transformation

- Cleaned and standardised raw datasets using Power Query.
- Applied merging and appending operations where required.
- Handled duplicate records and data inconsistencies.
- Prepared tables for analytical modelling.

**Power Query Transformations**

<!-- Replace the image path below with your Power Query screenshot location -->

![Power Query Transformations](Screenshots/power_query.png)

### 3. Data Modelling

- Identified fact and dimension tables based on business processes and data grain.
- Organised tables into an analytical data model.
- Established relationships between tables.
- Configured relationship cardinality and cross-filter directions.

**Power BI Data Model**

<!-- Replace the image path below with your data model screenshot location -->

![Power BI Data Model](Screenshots/after_cleaning_data_model.png)

---

## 🔄 Before vs. After Data Modelling

The initial dataset contained **23 raw source tables** with different structures and relationships.

After data cleaning and transformation using Power Query, these were reorganised into **13 structured model tables**, along with a separate measures table.

This helped create a more organised analytical data model using fact and dimension tables.

### Data Model Comparison

![Before and After Data Model](Screenshots/data_model_before_after_comparison.png)

**Key improvements:**
- Consolidated and reorganised raw business tables.
- Created structured fact and dimension tables.
- Established relationships between relevant tables.
- Improved the overall organisation of the data model.


---

## 🧠 Key Concepts Applied

- Fact Tables and Dimension Tables
- Data Grain
- Dimensional Data Modelling
- Star Schema
- One-to-Many Relationships
- Relationship Cardinality
- Cross-Filter Direction
- Active and Inactive Relationships
- Power Query Merge and Append

---

## 📊 Dashboard Preview

<!-- Replace the image path below with your dashboard screenshot location -->

![Dashboard Preview](Screenshots/dashboard.png)

---

## 📁 Repository Structure

```text
power-bi-sales-data-modelling/
│
├── README.md
│
├── Power BI/
│   └── Sales_Business_Data_Model.pbix
│
├── Dataset/
│   └── raw_tables.xlsx
│
└── Screenshots/
    ├── dataset_overview.png
    ├── power_query.png
    ├── data_model.png
    └── dashboard.png
```

---

## 🚀 How to Explore the Project

1. Download the dataset (.xlsx) file.
2. Open the `.pbix` file using Power BI Desktop.
3. If prompted, update the source file path to the downloaded Excel dataset.
4. Open Power Query to explore the data transformations.
5. Navigate to Model View to explore the relationships between tables.
6. Explore the dashboard report page, if included.

---

## 📌 Project Outcome

Organised multiple raw business datasets into a structured Power BI data model by applying data cleaning, transformation and dimensional modelling concepts.

The project demonstrates the ability to understand business data structures, work with multiple datasets and establish relationships that support reliable business analysis.

---

## 👤 Author

**Devansh**

💼 LinkedIn: https://www.linkedin.com/in/devanshverma71/

💻 GitHub: https://github.com/devansh771
