# JobVision: Exploring Trends in the Hiring World

## Project Overview
The job market is dynamic, shaped by economic trends, technology, and workforce demands.  
This project analyzes LinkedIn job postings to uncover insights into hiring trends, salary distributions, experience-level requirements, and remote work patterns.

**Stakeholders Benefiting from This Project:**
- **Job Seekers:** identify in-demand roles, salaries, and remote opportunities  
- **Employers & Recruiters:** refine hiring strategies  
- **Students & Academics:** align education paths with market demand  
- **Policymakers & Economists:** understand workforce trends  

## Dataset & Attributes
- **Source:** LinkedIn Job Postings Dataset (Kaggle)  
- **Original Columns:** 31 → **Selected Columns:** 11 essential attributes  
- **Key Columns:**  
  - Company Name  
  - Job Title  
  - Salary Range (Min & Max)  
  - Pay Period  
  - Location  
  - Experience Level  
  - Work Type (Full-time, Part-time, Contract)  
  - Remote Allowed  
  - Views & Applications  

Columns with redundancy or missing values were dropped.

## Insights & Visualizations
12 core insights were created using static and interactive visualizations:
1. Salary Distribution (Histogram, Box Plot)  
2. Salary by Experience Level (Box/Violin Plot)  
3. Job Postings by Work Type (Bar Chart)  
4. Job Postings by Experience Level (Bar Chart)  
5. Remote vs. On-Site Jobs (Pie/Bar Chart)  
6. Job Postings by Location (Choropleth Map)  
7. Popular Job Titles (Word Cloud, Bar Chart)  
8. Job Engagement – Views vs. Applies (Scatter Plot)  
9. Salary by Pay Period (Box/Violin Plot)  
10. Top Hiring Companies (Bar Chart)  
11. Application Rate by Work Type (Bar/Box Plot)  
12. Conversion Rate (Views → Applies) (Histogram/KDE Plot)

## Tools & Technologies
- **Python (Google Colab)**: Pandas, NumPy, Matplotlib, Seaborn, Plotly, WordCloud, GeoPandas  
- **Power BI**: interactive dashboards with filters, drill-downs, maps  

## Project Workflow
1. **Data Collection & Cleaning:** handled missing values, dropped irrelevant columns  
2. **Data Transformation:** standardized salary ranges, categorized job types & levels  
3. **Visualization:** created 12 key insights using Python and Power BI  

## Key Results
- Salaries generally increase with experience but vary by job role  
- Full-time roles dominate; remote jobs are growing  
- Tech hubs and certain regions show higher job posting density  
- High visibility of jobs does not always correlate with higher applications  

