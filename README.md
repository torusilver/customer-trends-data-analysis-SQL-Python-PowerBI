# customer-trends-data-analysis-SQL-Python-PowerBI

An end-to-end Customer Shopping Behavior Analysis project using Python, Pandas, SQL, and Power BI. Includes data loading, exploratory data analysis (EDA), data cleaning, feature engineering, SQL querying, and interactive dashboard development to uncover customer purchasing patterns, product trends, and actionable business insights.

## Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, and business insights using Python, SQL, and Power BI.

The project follows an end-to-end data analytics workflow, starting with data loading and exploratory data analysis, followed by data cleaning, SQL-based analysis, dashboard development, and report presentation.

The objective is to transform raw customer shopping data into meaningful insights that can support better business and marketing decisions.

## Dataset

- **Dataset:** Customer Shopping Behavior
- **Total Records:** 3,900
- **Original Features:** 18
- **Data Type:** Customer demographics, purchase details, product categories, payment methods, and shopping preferences.

Key attributes include:
- Customer ID and Age
- Gender and Location
- Item Purchased and Category
- Purchase Amount
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Payment Method
- Frequency of Purchases

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and manipulation |
| Pandas | Data cleaning and transformation |
| NumPy | Data processing |
| Jupyter Notebook | Analysis environment |
| PostgreSQL | SQL-based data analysis |
| MySQL | Database integration and querying |
| SQL Server | SQL-based data analysis |
| Power BI | Interactive dashboard development |
| Gamma | Presentation creation |

## Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas.
- Inspected the dataset structure, dimensions, and data types.
- Explored the initial records to understand the available attributes.

### 2. Exploratory Data Analysis (EDA)
- Generated descriptive statistics.
- Analyzed numerical and categorical columns.
- Identified missing values and examined data distributions.
- Explored customer demographics and purchasing patterns.

### 3. Data Cleaning & Transformation
- Handled missing values in the Review Rating column using category-wise mean imputation.
- Standardized column names for consistency.
- Created age groups using quantile-based segmentation.
- Converted purchase frequency into numerical day intervals.
- Removed unnecessary columns.
- Prepared the cleaned dataset for database analysis.

### 4. SQL Analysis
Performed SQL-based analysis using PostgreSQL, MySQL, and SQL Server.

The SQL analysis focuses on:
- Customer purchasing patterns.
- Product and category performance.
- Customer segmentation.
- Subscription behavior.
- Purchase frequency.
- Discount and promotional trends.

### 5. Power BI Dashboard
Developed an interactive Power BI dashboard to present key findings through visualizations and analytical summaries.

The dashboard helps explore customer behavior, purchasing trends, and product-related insights.

**Dashboard Preview**

Add your Power BI dashboard screenshot here.

### 6. Reporting & Presentation
- Created a project report summarizing the analysis and findings.
- Prepared a presentation using Gamma to communicate the project workflow, key insights, and business implications.

## Dashboard

The Power BI dashboard provides a visual overview of customer shopping behavior.

**Dashboard File:** `customer_behavior_dashboard.pbix`

## Results & Key Outcomes

- Successfully processed and analyzed 3,900 customer records.
- Identified and handled missing data in customer review ratings.
- Created additional features for customer age segmentation and purchase frequency analysis.
- Prepared structured data for SQL-based analysis.
- Developed an interactive Power BI dashboard for visual exploration.
- Documented the analytical workflow through a report and presentation.

## How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/customer-shopping-behavior-analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd customer-shopping-behavior-analysis
```

### 3. Install Dependencies

```bash
pip install pandas numpy sqlalchemy pymysql jupyter
```

### 4. Load the Dataset

Place `customer_shopping_behavior.csv` in the project directory.

### 5. Run the Jupyter Notebook

```bash
jupyter notebook
```

Open `Coustomer_Shopping_behavior.ipynb` and execute the cells sequentially.

### 6. Database Integration

Configure your database connection details before running the database integration section.

Update the database credentials and connection parameters according to your local MySQL setup.

### 7. Open the Power BI Dashboard

Open `customer_behavior_dashboard.pbix` using Microsoft Power BI Desktop.

## Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebook/
│   └── Coustomer_Shopping_behavior.ipynb
│
├── sql/
│   ├── postgresql_queries.sql
│   ├── mysql_queries.sql
│   └── sql_server_queries.sql
│
├── dashboard/
│   └── customer_behavior_dashboard.pbix
│
├── reports/
│   └── project_report.pdf
│
├── presentation/
│   └── project_presentation.pdf
│
└── README.md
```

*Note: Update the folder structure and filenames to match the actual files included in your repository.*


