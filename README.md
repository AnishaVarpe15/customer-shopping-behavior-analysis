# customer-shopping-behavior-analysis
Customer shopping behavior analysis with Python, PostgreSQL &amp; Power BI (guided project, credit: Amlan Mohanty).

Customer Shopping Behavior Analysis
An endtoend data analytics project that turns raw customer shopping data into business insights using Python, PostgreSQL and Power BI.
Acknowledgement: This is a guided project based on the tutorial COMPLETE Data Analytics Portfolio Project in 6 EASY Steps | Python + SQL + Power BI by Amlan Mohanty. I followed the workflow to learn the process and added my own work, listed under My Additions.
________________________________________
Table of Contents
•	Overview
•	Dataset
•	Tools
•	Steps
•	Dashboard
•	Results
•	My Additions
•	Project Structure
•	How to Run
•	Author
________________________________________
Overview
Business problem: Understand how different customers shop, which products and segments drive revenue, and how factors like discounts, subscriptions and age groups affect spending.
Goal: Clean the raw data, answer business questions with SQL, and present the findings in an interactive dashboard, a written report and a presentation.
Questions answered:
1.	Which customer segments (gender, age group) generate the most revenue?
2.	Which product categories and items sell the most?
3.	Do subscribed customers spend more than nonsubscribed customers?
4.	How do discounts and seasons affect purchases?
________________________________________
Dataset
•	File: customer_shopping_behavior.csv
•	Size: 3900 rows and 18 columns
•	Key columns:
Column	Description
customer_id	Unique customer identifier
age, age_group	Customer age and age bracket
gender	Customer gender
item_purchased, category	Product bought and its category
purchase_amount	Amount spent per purchase
location, season	Where and when the purchase was made
review_rating	Customer rating of the product
subscription_status	Whether the customer is subscribed
discount_applied	Whether a discount was used
previous_purchases	Number of earlier purchases
payment_method, shipping_type	Payment and delivery details
frequency_of_purchases	How often the customer buys
________________________________________
Tools
Purpose	Tool
Data loading, EDA and cleaning	Python (Pandas, Matplotlib, Seaborn), Jupyter Notebook
Database connection	SQLAlchemy, psycopg2
SQL analysis	PostgreSQL with pgAdmin (the queries also work on MySQL or SQL Server with small syntax changes)
Dashboard	Power BI Desktop
Presentation	Gamma
Version control	Git and GitHub
________________________________________
Steps
1. Data loading and EDA (Python)
•	Loaded the CSV into a Pandas DataFrame
•	Checked structure, data types, summary statistics and missing values
•	Explored distributions and relationships between columns
2. Data cleaning (Python)
•	Handled missing values (for example, filled missing review_rating values using a sensible groupbased method)
•	Standardized column names
•	Removed duplicate and redundant columns (for example, a column that repeated discount_applied)
•	Created new columns such as age_group and purchase_frequency_days
3. Loading into the database
•	Connected Python to PostgreSQL using SQLAlchemy
•	Loaded the cleaned DataFrame into a customer table
4. SQL analysis
Wrote queries using aggregations, grouping, filtering, subqueries and window functions to answer the business questions. All queries are in sql/shopping_analysis_queries.sql.
5. Power BI dashboard
•	Connected Power BI to the data
•	Built KPI cards, charts and filters for interactive exploration
6. Report and presentation
•	Wrote a short project report summarizing the method, findings and recommendations
•	Created a presentation with Gamma
________________________________________
Dashboard
Dashboard overview
Dashboard features:
•	KPI cards: total revenue, number of customers, average purchase amount, average rating
•	Revenue by category, gender and age group
•	Impact of subscription status and discounts
•	Slicers to filter by season, location and category
________________________________________
 Results

Key metrics
 3.9K customers in the dataset
 Average purchase amount of $59.76 (roughly $230K in total revenue)
 Average review rating of 3.75 out of 5

Key findings
 Clothing is the top category in both revenue (about $100K) and number of sales (about 1,700). Accessories comes second (about $75K), and the two together bring in roughly threequarters of total revenue.
 Footwear and Outerwear are much smaller, with Outerwear lowest in both revenue (about $18K) and sales volume.
 Only 27% of customers are subscribed, while 73% are not.
 Spending is spread evenly across age groups. Young Adults lead slightly in both revenue and number of purchases, but the gap to the other groups is small, so no single age group dominates.
 The average review rating of 3.75 is decent but leaves room for improvement.

Recommendations
 Focus marketing and stock on Clothing and Accessories, since they drive most of the revenue, and use them for promotions and bundles.
 Grow the subscriber base. With only 27% subscribed, a subscription offer (such as free shipping or member discounts) could increase repeat purchases. Compare subscriber and nonsubscriber spending first to confirm the benefit.
 Review Outerwear: check whether low sales are seasonal using the season filter, and if not, consider better pricing, promotion or a smaller range.
 Target all age groups, with extra campaigns for Young Adults, since they are the largest group by a small margin and no group is clearly ahead.
 Look into customer reviews to find why the rating is not higher, starting with the lowestrated categories.________________________________________
My Additions
Beyond the tutorial, I:
•	Customized the dashboard layout, colors or KPIs
•	Set up the Python, Jupyter and PostgreSQL environment myself and fixed connection issues
•	Documented the project with this README and a written report

________________________________________
Project Structure
customershoppinganalysis/
│
├── data/
│   └── customer_shopping_behavior.csv
├── notebooks/
│   └── customer_shopping_analysis.ipynb
├── sql/
│   └── shopping_analysis_queries.sql
├── dashboard/
│   └── customer_shopping_dashboard.pbix
├── images/
│   └── dashboard_overview.png
├── report/
│   └── project_report.pdf
└── README.md
________________________________________
How to Run
1. Clone the repository
git clone https://github.com/AnishaVarpe15 /customer-shopping-behavior-analysis.git
cd customer-shopping-behavior-analysis
2. Install the required libraries
pip install notebook pandas matplotlib seaborn sqlalchemy psycopg2binary
3. Run the notebook
jupyter notebook
Open notebooks/customer_shopping_analysis.ipynb and run all cells from top to bottom.
4. Set up the database
•	Install PostgreSQL and pgAdmin, and create a database (for example customer_behavior).
•	In the notebook, update the connection settings (username, password, host, port, database name). Use your own credentials and never commit your real password to GitHub.
•	Run the load cell to create the customer table.
5. Run the SQL queries Open sql/shopping_analysis_queries.sql in pgAdmin's Query Tool and run the queries.
6. Open the dashboard Open dashboard/customer_shopping_dashboard.pbix in Power BI Desktop. If the data does not load, click Refresh or point the data source to your own database or the CSV file.
________________________________________
Author
Anisha Varpe B.Tech IT Student | Aspiring Data Analyst

