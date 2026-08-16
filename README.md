# HR Attrition Analysis Dashboard | Power BI

## 📌 Project Overview
This project analyzes employee attrition patterns across departments, roles, locations, and performance ratings using a real-world-style HR dataset of **4,568 employees**. The goal is to identify *where* and *why* attrition is happening, so HR teams can take targeted retention action.

## 🎯 Business Questions Answered
- What is the overall attrition rate, and how has it trended over time?
- Which departments and roles have the highest exit counts?
- Does performance rating, salary, or experience level correlate with attrition?
- Which locations and age groups show the highest attrition?

## 🗂️ Dataset
- **Source:** HR employee records (Employee ID, Department, Role, Salary, Age, Experience, Location, Performance Rating, Joining/Exit Dates, Promotion, Bonus, Attrition status)
- **Size:** 4,568 employee records (post-cleaning)
- **Data quality issues handled:** embedded header row, hidden control characters in text fields, malformed age values, duplicate employee IDs

## 🛠️ Tools & Skills Used
- **Power Query:** Data cleaning (removing corrupted rows, fixing data types, trimming hidden characters, standardizing dates)
- **DAX:** Custom measures and calculated columns (Attrition Rate %, Average Tenure, Age Grouping, Status flag)
- **Power BI:** Interactive multi-page dashboard with slicers, cross-filtering, and drill-down visuals

## 📊 Dashboard Pages

**Page 1 — Overview**
- KPI cards: Total Employees, Total Exits, Attrition Rate %, Average Salary, Average Tenure
- Attrition trend by year
- Attrition by department
- Attrition by age group
- Attrition by performance rating
- Interactive slicers: Department, Attrition, Location

**Page 2 — Deep Dive**
- Average salary by attrition status
- Average experience by attrition status
- Attrition by role
- Attrition by location
- Detailed employee-level table

## 🔑 Key Insights
- Overall attrition rate stands at **~49.9%**, notably concentrated in the **Legal (310 exits)** and **HR (293 exits)** departments.
- The **36–45 age group** shows the highest exit count (610), suggesting attrition isn't limited to early-career employees.
- Employees who exited have **similar average experience (~9.5 years)** to those who stayed, indicating attrition isn't purely experience-driven — other factors (role, department, compensation) likely play a bigger part.
- Attrition is fairly evenly distributed across performance ratings (High/Average/Low all in the 32–34% range), suggesting the company is **losing good performers too**, not just underperformers — a red flag worth investigating further.
- Location-wise attrition is fairly balanced across cities (318–353 exits), suggesting attrition drivers are more role/department-based than geography-based.

## 📈 Recommendations (Business Angle)
- Investigate retention specifically within the Legal and HR departments — process, workload, or compensation review may be needed.
- Since high performers are exiting at a similar rate to low performers, consider reviewing engagement and growth opportunities for top talent to prevent loss of critical skills.

## 📁 Files in this Repo
- `HR_Attrition_Dashboard.pbix` — Power BI file
- `screenshots/` — Dashboard page images
- `HR_Dataset_Cleaned.csv` — Cleaned dataset used for analysis

---
*Built as part of a Data Analyst portfolio project. Feedback welcome!*
