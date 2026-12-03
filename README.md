# Student-Study-Habits-AI-Impact
## Project Overview
This project analyzes student study habits, attendance, AI tool usage, and their relationship with final exam performance using Microsoft Power BI.
The dashboard explores patterns in student academic performance and presents the findings through interactive visualizations and KPI cards.
## Project Objectives
- Analyze the relationship between study hours and exam scores.
- Compare exam scores across AI usage groups.
- Understand the relationship between attendance and academic performance.
- Identify student performance categories.
- Present insights through an interactive dashboard.
## Tools Used
- Microsoft Power BI Desktop
- Power Query – Data cleaning and transformation
- DAX – Calculated columns and measures
## Dataset Information
The dataset contains 5,000 student records and 8 original columns.
| Column | Description |
|---|---|
| Student_ID | Unique student identifier |
| Study_Hours_Per_Day | Daily study hours |
| Attendance_Percentage | Student attendance |
| AI_Tools_Usage_Hours | Daily AI tool usage |
| AI_Usage_Purpose | Purpose of AI usage |
| Sleep_Hours_Per_Night | Daily sleep hours |
| Previous_GPA | Previous academic GPA |
| Final_Exam_Score | Final exam score |
## Data Cleaning and Transformation
The following steps were performed:
- Checked column data types.
- Inspected missing values and errors using Power Query column profiling.
- Handled missing numerical values using median replacement.
- Checked for duplicate records and Student IDs.
- Created calculated columns to group study hours, AI usage, and student performance.
- Created an attendance grouping column for comparison.
The category thresholds were defined specifically for this project and are not official academic grading standards.
## DAX Measures
The following measures were created:
- Total Students
- Average Exam Score
- Highest Exam Score
- Lowest Exam Score
- Average Study Hours
- Average Attendance
- Average AI Usage
## Dashboard Features
The interactive dashboard includes:
### KPI Cards
- Total Students
- Average Exam Score
- Highest Exam Score
- Lowest Exam Score
- Average Study Hours
- Average Attendance
- Average AI Usage
### Visualizations
1. Study Hours vs Average Exam Score
2. AI Usage Group vs Average Exam Score
3. Student Performance Distribution
4. Average Exam Score by Attendance Group
### Interactive Slicers
- Study Hours Group
- AI Usage Group
- AI Usage Purpose
## Key Findings
- Total students analyzed: 5,000.
- Average exam score: 69.58.
- Average study hours: 4.52 hours per day.
- Average attendance: 81.52.
- Average AI usage: 1.40 hours per day.
- Students in the Very High study-hours group had an average exam score of 83.
- Students in the Excellent attendance group had an average exam score of 73.
- The High AI Usage group had an average exam score of 72, compared with 67 for the No Usage group.
- Average performance was the largest performance category, representing 46.88% of students.
*Group-level exam scores are rounded to whole numbers as displayed in the dashboard.*
## Conclusion
The analysis identifies associations between study hours, attendance, AI tool usage, and student exam performance.
The dashboard helps explore these patterns through interactive filters and visualizations. The findings describe the available dataset and do not establish causal relationships.
## Dashboard Preview
![Student Study Habits & AI Impact Analysis Dashboard](Screenshot%202026-12-03%20211419.png)
**Note:** Add your actual Power BI dashboard screenshot to the `images` folder and name it `dashboard.png`.
## Project Structure
```text
Student-Study-Habits-AI-Impact/
│
├── dataset/
│   └── student_study_habits_ai_impact.csv
│
├── images/
│   └── dashboard.png
│
├── Student_Study_Habits_AI_Impact_Analysis.pbix
│
└── README.md
```
## Author
**Manda Srujana**
Aspiring Data Analyst
Skills demonstrated: Power BI, Power Query, DAX, Data Cleaning, Data Visualization, and Data Analysis.
