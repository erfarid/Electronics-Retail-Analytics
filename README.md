# Electronics Retail Analytics

**Repository Maintainer:** Md Farid

## Project Overview

A Business Intelligence and Data Analytics project focused on global electronics retail performance using Python, SQL and Power BI. The project transforms raw retail data into actionable insights to support sales optimization, customer analysis, product profitability and business decision-making.

## Technology Stack

- **Business Intelligence:** Microsoft Power BI
- **Database:** MySQL, SQL
- **Programming:** Python
- **Data Processing:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn, Plotly
- **Development Tools:** Jupyter Notebook, VS Code, Git, GitHub

## Key Features

- Data cleaning, preprocessing and transformation.
- Integration of multiple retail datasets.
- SQL database management and analytical queries.
- Exploratory Data Analysis (EDA).
- Interactive Power BI dashboards.
- Customer demographics and purchasing behaviour analysis.
- Sales trends and revenue performance monitoring.
- Product profitability and category analysis.
- Store performance and geographical analysis.
- International currency exchange analysis.

## Data Processing Workflow

Raw Data → Data Cleaning → Data Transformation → SQL Database → Data Analysis → Power BI Reporting → Business Insights

## Power BI Dashboard

The interactive Power BI report covers:

- Sales and revenue performance.
- Customer purchasing patterns.
- Product and category performance.
- Profitability analysis.
- Regional and store performance.

**Dashboard file:** `dataspark.pbix`

## Repository Structure

| File | Description |
|---|---|
| `cleaning_data.ipynb` | Data cleaning and preprocessing |
| `merging.ipynb` | Dataset integration |
| `Analysis.ipynb` | Exploratory data analysis |
| `dataspark_sql.ipynb` | Database connectivity and SQL analysis |
| `customer_analysis1.sql` | Customer analytics |
| `product_analysis.sql` | Product analytics |
| `sales_analysis.sql` | Sales performance analysis |
| `stores_analysis.sql` | Store performance analysis |
| `dataspark.pbix` | Power BI dashboard |
| `requirements.txt` | Python dependencies |

## Installation and Setup

### Prerequisites

- Python 3.8+ (subject to dependency compatibility)
- MySQL Server
- Jupyter Notebook or Visual Studio Code
- Microsoft Power BI Desktop
- Git

### 1. Clone the Repository

    git clone https://github.com/erfarid/Electronics-Retail-Analytics.git
    cd Electronics-Retail-Analytics

### 2. Create a Virtual Environment

    python3 -m venv .venv

Activate on macOS or Linux:

    source .venv/bin/activate

Activate on Windows:

    .venv\Scripts\activate

### 3. Install Project Dependencies

    pip install -r requirements.txt

Alternatively, install the main dependencies manually:

    pip install pandas numpy matplotlib seaborn scikit-learn mysql-connector-python plotly notebook

### 4. Database Setup

Create a MySQL database:

    CREATE DATABASE dataspark;

Configure the Python database connection:

    import mysql.connector

    connection = mysql.connector.connect(
        host="localhost",
        user="your_username",
        password="your_password",
        database="dataspark"
    )

    cursor = connection.cursor()

Update the database credentials according to your local environment and create the required tables. PostgreSQL can also be used with appropriate connector and SQL syntax changes.

### 5. Run Jupyter Notebooks

    jupyter notebook

Execute the notebooks for data cleaning, dataset integration, exploratory data analysis and database operations.

Alternatively, use VS Code with the Python and Jupyter extensions.

### 6. Power BI Integration

1. Open Microsoft Power BI Desktop on Windows.
2. Open `dataspark.pbix`.
3. Configure the database connection or existing data sources.
4. Refresh the dataset.
5. Explore interactive reports and business KPIs.

## Business Applications

- Sales and profitability monitoring.
- Customer segmentation.
- Inventory planning and optimization.
- Regional performance analysis.
- Business intelligence and operational reporting.
- Data-driven decision-making.

## Future Enhancements

- Automated ETL pipelines.
- SQL stored procedures and scheduled jobs.
- Advanced DAX calculations.
- Automated data quality validation.
- Sales forecasting and predictive analytics.

## Maintainer

**Md Farid**

[GitHub Profile](https://github.com/erfarid)


