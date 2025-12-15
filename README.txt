CUSTOMER BEHAVIOR ANALYSIS PROJECT
==================================

FILES
-----
- customer_shopping_dataset.csv: Raw dataset (3,900 records)
- cleaned_customer_dataset.csv: Processed dataset
- data_Analysis.ipynb: Data cleaning and KPI analysis
- customer_behaviour_sqlQueries.sql: 10 SQL analytical queries
- customer_behaviour_dashboard.pbix: Power BI dashboard

TECHNOLOGIES
------------
Python, Pandas, MySQL, SQLAlchemy, Power BI

SETUP
-----
1. Install packages:
   pip install pandas mysql-connector-python SQLAlchemy pymysql jupyter

2. Create MySQL database:
   - Database name: customer_behaviour
   - Table: customer_table
   - Update credentials in notebook (username, password, host, port)

3. Run data_Analysis.ipynb cells sequentially

FEATURES
--------
- Data cleaning and transformation
- Missing value handling
- Feature engineering (age groups, purchase frequency)
- KPI analysis (10 categories)
- SQL queries for business insights
- Power BI visualization

KPIs ANALYZED
-------------
Customer metrics, Revenue metrics, Subscription metrics, Customer segmentation,
Demographic metrics, Product metrics, Marketing metrics, Operational metrics,
Payment metrics, Geographic metrics
