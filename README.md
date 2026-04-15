📊 Multimodal Data Exploration: Education & Unemployment Analysis
📌 Project Overview

This project focuses on multimodal data exploration by combining education data and unemployment data across U.S. states. The goal is to uncover hidden patterns and relationships between educational performance, funding, and unemployment rates.

By merging datasets from different sources, this project demonstrates how data fusion can provide deeper insights compared to analyzing datasets individually.

🎯 Objectives
Combine heterogeneous datasets (education + unemployment)
Perform data cleaning and preprocessing
Analyze correlations between education metrics and unemployment
Build a predictive model using Linear Regression
Visualize insights using plots and correlation matrices
Discuss how AI can automate data integration and analysis
📂 Dataset Description
1. Education Dataset (states_all.csv / edu.csv)

Contains:

Enrollment data
Educational expenditure
Average math and reading scores
2. Unemployment Dataset (Unemployment in America Per US State.csv / unemp.csv)

Contains:

State-wise unemployment rates
Year-wise trends
3. Fused Dataset (fusion_data.csv)
Result of merging both datasets on State and Year
Used for analysis and modeling
⚙️ Data Preprocessing

Steps performed:

Handling missing values using fillna()
Selecting relevant numerical features
Merging datasets using common keys (State, Year)
Cleaning inconsistent column names
📊 Exploratory Data Analysis (EDA)
Scatter plots (e.g., Math Score vs Unemployment)
Correlation matrix visualization
Identification of trends and relationships
🤖 Model Implementation

We used Linear Regression from scikit-learn.

Features Used:
Enrollment
Total Expenditure
Average Math Score
Average Reading Score
Target:
Unemployment Rate
Evaluation Metric:
RMSE (Root Mean Squared Error)
