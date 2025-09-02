## Amazon Retail Sales Analytics  

This project was developed as part of my Data Analytics learning journey to practice a complete workflow:  
from raw data cleaning in Python (Pandas & Jupyter Notebooks), to Exploratory Data Analysis (EDA), and finally to building an interactive dashboard in Power BI.  

The dataset contains product-level information such as names, prices, discounts, categories, ratings, reviews, and users.  
The main objective was to analyze customer and product behavior, extract insights, and visualize key patterns.  

---
This project showcases the end-to-end workflow expected from a Data Analyst Intern:  
1. **Data Wrangling (Python - Pandas, NumPy)**: Handling missing values, cleaning text fields, converting datatypes, and computing derived metrics.  
2. **Exploratory Analysis (Python - Pandas, Matplotlib/Seaborn optional)**: Summarizing distributions, correlations, and category-level comparisons.  
3. **Data Visualization & Business Insights (Power BI)**: Designing interactive dashboards with KPIs, trend analysis, and customer behavior insights.  

By combining Python for preprocessing and Power BI for business storytelling, I demonstrate the ability to work across the full analytics pipeline — from raw data to insights that support decision-making.  

## Project Workflow  

1. **Data Cleaning (Python, Pandas in Jupyter Lab)**  
   - Removed duplicates and irrelevant columns.  
   - Handled missing values.  
   - Standardized numerical fields (prices, discounts, ratings).  
   - Exported the cleaned dataset to `data/amazon_clean.csv`.  

2. **Exploratory Data Analysis (EDA)**  
   - Examined distributions of price, rating, and discount.  
   - Identified outliers and skewness in product pricing.  
   - Reviewed categorical distributions such as product categories.  

3. **Power BI Dashboard**  
   - Built an interactive dashboard to monitor and explore:  
     - Total number of products available.  
     - Average rating and customer feedback patterns.  
     - Price distribution across categories.  
     - Discount behavior and its relationship with pricing.  
     - Review sentiment indicators.  

---

## Visualizations in Power BI

### KPI Cards (Overview)
Quick snapshot of catalog size and overall product health.

<img src="images/dashboard_kpis.png" width="600"/>

### Price Distribution
Shows how products are distributed across different price ranges.

<img src="images/price_distribution.png" width="600"/>

### Average Rating by Category
Compares product satisfaction across categories using ratings.

<img src="images/rating_distribution.png" width="600"/>
---

## Key Insights
- Most products cluster in the mid-price range, with a few premium outliers.  
- Discounts vary widely but don’t always improve ratings.  
- Customer satisfaction remains high overall, with some categories underperforming.  

---
## Repository Structure

Amazon-Retail-Sails-Analytics/
├── data/ # Raw and cleaned datasets
├── notebooks/ # Jupyter notebooks (data cleaning, EDA)
├── powerbi/ # Power BI report files (.pbix)
├── images/ # Dashboard screenshots for README
└── README.md # Project documentation

---
## Conclusions  

- The data shows a strong price sensitivity, meaning discounts can heavily impact customer decision-making.  
- Customer satisfaction is stable but companies could leverage review analysis to improve weaker categories.  
- From an analytical perspective, having structured KPIs and dashboards helps decision-makers identify trends quickly and allocate resources.  


---
## Tools & Technologies  
- Python (Pandas, Jupyter Lab) → Data Cleaning & Preprocessing  
- Power BI → Interactive Dashboard & Data Visualization  
- GitHub → Project documentation and portfolio showcase

<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=Jupyter&logoColor=white" alt="Jupyter"/>
  <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy"/>
  <img src="https://img.shields.io/badge/PowerBI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
</p>

---

## About This Project  

This project was created to simulate the workflow of a **Data Analyst Intern**:  
cleaning messy retail data, exploring it with Python, and presenting clear business insights with Power BI dashboards.  

It reflects my ability to:  
- Handle real-world data problems by cleaning and preparing raw retail datasets using **Pandas** for tabular operations and **NumPy** for efficient numerical handling.  
- Extract actionable insights by performing exploratory data analysis (EDA), identifying pricing patterns, discount behaviors, and customer satisfaction trends.  
- Communicate results visually and professionally by creating an interactive **Power BI dashboard** with KPIs, charts, and slicers that tell a clear business story.  


---
## Resources
- Dataset: [Amazon Retail Dataset (https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset)]  
- Documentation: [Pandas, Numpy, Power BI official docs (https://numpy.org/doc/)] 
- Inspiration: [Portfolio-style analytics projects from data community (https://dribbble.com/search/dashboard)] 


---
