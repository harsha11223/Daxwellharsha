Daxwell Sales Analysis & Customer Segmentation
An end-to-end Data Analysis and Machine Learning project focused on sales performance evaluation and customer segmentation using Python.

Project Overview
The Daxwell Project analyzes sales data to uncover business insights and identify customer segments using clustering techniques.

This project covers:
Data cleaning and preprocessing
Exploratory Data Analysis (EDA)
Data visualization
Feature engineering
Customer segmentation using K-Means
Dimensionality reduction using PCA
The goal is to transform raw sales data into meaningful insights that support data-driven decision-making.

Tech Stack
Python
Pandas & NumPy – Data manipulation and analysis
Matplotlib, Seaborn, Plotly – Data visualization
Scikit-learn – Machine learning (KMeans, StandardScaler, PCA)

Dataset Processing Steps
Data Loading & Inspection
Loaded CSV file into Pandas DataFrame

Checked:
Shape of dataset
Column names
Data types
Missing values
Duplicate rows
Memory usage
Displayed summary statistics using describe()
Previewed data using head()
Data Cleaning
Converted Date column into datetime format
Removed duplicate rows
Checked unique values per column
Handled missing values if present
Created a copy of dataset (sales_data) to avoid modifying original data
Feature Engineering
From the Date column, extracted:
Year
Month
Quarter
Day of Week

Example:
2024-01-15 → Year: 2024, Month: 1, Quarter: 1, Monday = 0

This enabled time-based trend analysis.
Exploratory Data Analysis (EDA)
Sales Aggregation

Total sales by country
Sales by product category

Top 10 products by total sales
Time-Based Analysis
Monthly sales trends
Quarterly performance
Sales by day of the week
Pivot Table & Heatmap
Created pivot table summarizing:
Rows → Country
Columns → Category
Values → Total Net Sales
Used heatmap visualization:
annot=True → Display numbers inside cells
fmt='.0f' → No decimal values

cmap='YlGnBu' → Yellow–Green–Blue color scheme

Darker colors indicate higher sales, lighter colors indicate lower sales.
