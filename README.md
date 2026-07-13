# BMW Sales Performance Insights (2010-2024)

## Project Overview
This project provides a comprehensive exploratory data analysis (EDA) of BMW worldwide sales records from 2010 to 2024. The analysis investigates trends in sales volume, regional performance, pricing strategies, and consumer preferences (fuel type, transmission, color).

## Dataset
The dataset contains 50,000 records detailing:
*   **Descriptive Data:** Model, Year, Region, Color.
*   **Technical Specifications:** Fuel_Type, Transmission, Engine_Size_L, Mileage_KM.
*   **Financial & Performance Data:** Price_USD, Sales_Volume, Sales_Classification.

## Key Findings
*   **Uniformity:** The data exhibits an unusually high degree of uniformity across regions, years, and models, suggesting it may be a synthetic or pedagogical dataset rather than real-world raw sales data.
*   **Correlation:** Statistical analysis reveals a near-zero correlation ($r \approx 0.0001$) between Engine Size/Mileage and Price, which deviates from standard automotive market logic.
*   **Performance:** 2022 was identified as the peak sales year, while regional performance shows remarkably balanced distribution across all analyzed territories.

## Contents
*   `bmw_sales_analysis.ipynb`: The Jupyter Notebook containing the full analysis, data cleaning, and visualizations.

## Requirements
*   Python 3.x
*   pandas
*   matplotlib
*   seaborn

Dataset: https://www.kaggle.com/datasets/ahmadrazakashif/bmw-worldwide-sales-records-20102024/data
