# HR Analytics Dashboard

## Project Overview
This project features an interactive Human Resources Analytics Dashboard built with Power BI. It is designed to help organizations uncover key insights into employee attrition, workforce demographics, and overall job satisfaction. By analyzing various employee attributes, the dashboard empowers HR teams to make data-driven decisions that improve retention, optimize compensation strategies, and enhance workplace policies.

## Dataset Description
The project utilizes a relational data model consisting of a central fact table and several dimension (lookup) tables:

* **HR_Data.csv (Fact Table):** Contains core employee records, historical data, and performance metrics.
* **Departments.csv (Dimension):** Maps department IDs to specific department names (e.g., Research & Development, Sales, Human Resources).
* **Jobs.csv (Dimension):** Maps job IDs to respective job roles (e.g., Laboratory Technician, Sales Executive, Research Scientist).
* **Education.csv (Dimension):** Maps education IDs to specific fields of study (e.g., Life Sciences, Medical, Marketing).

### Key Metrics & Data Points
* **Demographics:** Age, Age Group, Gender, Marital Status, Education.
* **Job Information:** Department, Job Role, Job Level, Job Involvement, Total Working Years, Years at Company, Years in Current Role.
* **Compensation:** Monthly Income, Salary Slabs, Percent Salary Hike, Daily Rate, Hourly Rate, Stock Option Level.
* **Employee Satisfaction & Performance:** Environment Satisfaction, Job Satisfaction, Relationship Satisfaction, Performance Rating, Work-Life Balance.
* **Attrition Factors:** Attrition Status (Yes/No), Business Travel Frequency, Distance From Home, OverTime, Num Companies Worked.

## Project Workflow
1.  **Data Ingestion & Cleaning:** Raw CSV files were imported into Power BI. Data types were verified, and structured formatting was applied using Power Query.
2.  **Data Modeling:** Established a Star Schema by creating active one-to-many relationships between the central `HR_Data` fact table and the lookup tables (`Departments`, `Jobs`, `Education`) using their respective primary keys.
3.  **DAX Calculations:** Created custom measures and calculated columns using Data Analysis Expressions (DAX) to aggregate critical metrics such as overall attrition rate, average monthly income, and dynamic employee counts.
4.  **Data Visualization:** Designed an interactive dashboard with slicers and key performance indicators (KPIs) to filter data dynamically by department, age group, gender, and job role.

## Dashboard Features
* **Executive Summary:** High-level KPIs displaying total employees, active employees, and the overall attrition rate.
* **Attrition Analysis:** Visual breakdowns of attrition by department, age group, and gender to identify high-risk workforce segments.
* **Income & Compensation:** Analysis of average monthly income across different job roles, salary slabs, and their correlation with employee turnover.
* **Workplace Environment:** Insights into how factors like distance from home, business travel frequency, and overtime affect an employee's decision to stay or leave.

## How to Use This Repository
1.  Clone or download the repository to your local machine.
2.  Ensure you have [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/) installed.
3.  Open the `HR_Analytics_Dashboard.pbix` file.
4.  Interact with the dashboard using the built-in slicers and cross-filtering capabilities to explore the insights.
