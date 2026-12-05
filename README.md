# Graduate Employability & Placement Analysis

## 📌 Project Overview

The **Graduate Employability & Placement Analysis** project focuses on analyzing students' academic performance, technical skills, soft skills, internship experience, and placement outcomes.

The main objective is to identify the factors associated with student employability, understand skill gaps, analyze placement trends, and evaluate salary packages across different job roles.

This project uses **Excel, Python, and Power BI** to perform data preparation, exploratory data analysis, visualization, and interactive reporting.

## 🎯 Project Objectives

- Analyze the overall student placement rate.
- Compare placement performance across different departments.
- Evaluate students' technical and soft skills.
- Understand the relationship between internship experience and placement outcomes.
- Compare academic performance (CGPA) based on placement status.
- Analyze average salary packages across different job roles.
- Identify skill gaps and areas for improvement.

## 🛠️ Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Microsoft Excel | Dataset inspection and initial preparation |
| Python | Data cleaning, merging, feature engineering and EDA |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Power BI | Interactive dashboard and reporting |

## 📂 Project Structure

```text
Graduate-Employability-Analysis/
│
├── data/
│   ├── Original_Employability_Analysis.xlsx
│   └── Graduate_Employability_Analysis_Final.csv
│
├── notebooks/
│   └── Graduate_Employability_Analysis using libraries.ipynb
│
├── powerbi/
│   └── Graduate Employability & Placement Analysis Dashboard.pbix
│
├── images/
│   └── Dashboard.png
│
└── README.md
```

## 📊 Dataset Description

The dataset contains **300 student records** and includes information about:

- Student Details: Department, Graduation Year, CGPA and Backlogs.
- Skills Assessment: Python, SQL, Excel, Communication, Aptitude and Problem-Solving scores.
- Experience & Training: Internship, Internship Duration, Certifications, Projects and Training Hours.
- Placement Records: Placement Status, Company Name, Job Role, Package and Interview Attempts.

The four datasets were merged using `Student_ID` to create the final analytical dataset.

## 🐍 Python Analysis

Python was used for data preparation and detailed exploratory data analysis.

### Key Activities

- Imported and inspected multiple Excel sheets.
- Checked missing values and duplicate records.
- Merged four datasets using Pandas.
- Created additional analytical columns:
  - Technical Skills Average
  - Soft Skills Average
  - Overall Skills Average
  - Technical-Soft Skills Gap
- Performed exploratory data analysis.
- Created visualizations using Matplotlib and Seaborn.
- Identified meaningful business insights.

## 📈 Key Findings & Business Insights

### 1. Overall Placement Analysis
- Total Students: 300
- Placed Students: 216
- Not Placed Students: 84
- Overall Placement Rate: 72%

### 2. Department-wise Placement Analysis
- CSE recorded the highest placement rate at 77.01%.
- Civil recorded the lowest placement rate at 65.52%.

### 3. Skills Analysis
- Average Technical Skills Score: 74.28
- Average Soft Skills Score: 71.26
- Technical skills scored approximately 3.02 points higher than soft skills.

### 4. Internship Analysis
- Students with internship experience had a placement rate of 76.11%.
- Students without internship experience had a placement rate of 65.83%.
- The difference was approximately 10.28 percentage points.

### 5. CGPA Analysis
- Average CGPA of Placed Students: 7.80
- Average CGPA of Not Placed Students: 7.21

### 6. Salary Package Analysis
- Average Salary Package: 6.39 LPA
- Minimum Package: 3.02 LPA
- Maximum Package: 9.70 LPA

## 📊 Power BI Dashboard

An interactive Power BI dashboard was developed to present the key findings through KPI cards, charts, and visual comparisons.

### Dashboard Features

- Total Students
- Placed Students
- Not Placed Students
- Placement Rate
- Average Salary Package
- Department-wise Placement Analysis
- Technical vs Soft Skills Analysis
- Internship Distribution and Placement Analysis
- CGPA Comparison by Placement Status
- Average Salary Package by Job Role

**Dashboard Preview:**

![Graduate Employability Dashboard](images/Dashboard.png)

## 💡 Conclusion

This project provides insights into graduate employability by analyzing academic performance, skill assessments, internship experience, placement outcomes, and salary packages.

The analysis highlights differences in placement outcomes across departments and skill areas. It also identifies an association between internship experience and placement rates.

The findings can help educational institutions understand employability trends and identify areas where students may benefit from additional skill development and practical experience.

