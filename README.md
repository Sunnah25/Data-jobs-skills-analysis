# 📊 Data Jobs Skills Analysis

An analysis of the most **in-demand skills** and their associated **median salaries** in the data job market, built entirely in Microsoft Excel using real-world job posting data.

![Dashboard Preview](images/dashboard.png)

---

## 📋 Project Overview

This project analyses a dataset of real data science job postings to answer two key questions:

- **Which skills are most in demand** across data roles?
- **Which skills are associated with the highest median salaries?**

The result is an interactive Excel dashboard that lets you filter by job title and instantly see how skill demand and pay shift across roles like Data Analyst, Data Engineer, Data Scientist and more.

---

## 🔍 Key Findings

- **SQL** and **Python** dominate demand — appearing in 59% and 58% of job postings respectively, making them non-negotiable for most data roles.
- **Spark** commands the highest median salary at **$140,000**, though it appears in only 18% of postings — high reward, niche demand.
- **AWS** follows closely at **$135,000** median salary, reflecting the premium placed on cloud skills.
- **Excel** itself appears in 17% of postings with a $92,500 median — a solid foundation skill, but not a differentiator on its own.
- **R** appears in 23% of postings at $119,500 median — valuable in analytical and research-heavy roles.

---

## 📁 Repository Structure

```
data-jobs-skills-analysis/
│
├── data/
│   └── data_jobs_salary_all.xlsx          # Raw dataset (Luke Barousse — real job postings 2023)
│
├── analysis/
│   └── Full_analysis.xlsx                 # Full Excel workbook with Power Query, Pivot Table & chart
│
├── images/
│   └── dashboard.png                      # Screenshots of the final dashboard and others
│   └── other images
│
└── README.md
```

---

## 🛠️ Tools & Techniques Used

| Tool | Purpose |
|------|---------|
| **Power Query** | Data import, cleaning, and transformation |
| **Pivot Table** | Aggregating skill counts and median salaries |
| **Power Pivot** | Data modeling and managing relationships for advanced analysis |
| **Combo Chart** | Visualising demand vs salary side by side |
| **Slicers** | Filtering the dashboard by job title interactively |
| **DAX / Calculated Fields** | Computing skill likelihood as % of total postings |

---

## 🔄 How It Was Built

### 1. Data cleaning with Power Query
- Loaded the raw CSV of job postings into Power Query
- Removed rows where `job_skills` was null
- Stripped brackets and quotes from the skills list format `['python', 'sql']`
- Split skills by comma delimiter so each skill occupied its own row
- Trimmed whitespace from all skill values
- Loaded the clean table back into Excel

  ![Power Query](images/powerQuery1.png)
  ![Power Query](images/powerQuery2.png)

### 2. Data modelling & analysis with Power Pivot
- Built a data model in Power Pivot to handle large-scale data efficiently
- Created relationships between fields where necessary
- Defined measures including median salary and **Skill Likelihood**
- Used DAX to compute skill likelihood as a percentage of total postings

  ![Power Pivot](images/jobSkills_powerPivot.png)
  ![Power Pivot](images/powerPivot_Diagram.png)

### 3. Analysis with Pivot Table
- Built a Pivot Table from the cleaned data
- Rows: `job_skills`
- Values: Count of `job_skills` (demand) and Median of `salary_year_avg`
- Added a calculated field for **Skill Likelihood** — skill count as a percentage of total postings
- Sorted by count descending to surface the most in-demand skills

  ![Pivot Table](images/pivotTable_fields.png)

### 4. Dashboard with Combo Chart & Slicer
- Created a combo chart: bar series for median salary, diamond markers for skill likelihood %
- Added a `job_title_short` slicer so the dashboard filters dynamically by role
- Formatted axes, titles, and colours for a clean, readable layout


---

## 📊 Dashboard

The final dashboard shows the **top skills** ranked by demand, with median salary overlaid so you can see both dimensions at once. Use the slicer on the right to filter by job title.

![Dashboard](images/dashboard.png)

---

## 📂 Data Source

**Dataset:** Real-world data science job postings (2023)  
**Source:** [Luke Barousse — Excel for Data Analytics Course](https://github.com/lukebarousse/Excel_Data_Analytics_Course)  
**Size:** ~785,000 job postings before cleaning

---

