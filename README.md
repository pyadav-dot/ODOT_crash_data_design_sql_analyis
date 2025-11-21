# ODOT_crash_data_design_sql_analyis
Relational database &amp; SQL analysis of Oregon crash data using Python &amp; SQLite
## Project Title
**Designing a Database and Answering Questions using Oregon Crash Dataset**

---

## Objective
This project focuses on analyzing motor vehicle crash data from the Oregon Department of Transportation (ODOT), covering 10 years of reported crashes. The dataset includes detailed information about location, time, road and weather conditions, vehicles, participants, and contributing factors.  

**Goals:**  
- Build a clean, structured relational database.  
- Apply data engineering techniques to prepare and load data.  
- Answer meaningful analytical questions using SQL.  
- Lay the groundwork for future predictive analytics and ML modeling.

---

## Tools & Technologies
- **Languages & Analysis:** Python, Pandas, NumPy  
- **Databases:** SQLite, SQL  
- **Visualization:** Matplotlib, Seaborn  
- **Machine Learning (Future Work):** Regression, Classification, Predictive Modeling  
- **Other Tools:** Jupyter Notebook, Git/GitHub  

---

## Database Design
Created a relational database with **three main tables**:  

1. **Crashes:** Stores crash-level information  
2. **Vehicles:** Stores vehicle-level details; linked to `Crashes` via foreign key  
3. **Participants:** Stores participant-level details; linked to `Vehicles` via foreign key  

**Key Features:**  
- Primary keys ensure unique identification for each record.  
- Foreign keys maintain relational integrity between tables (Crashes → Vehicles → Participants).  
- Schema defined using SQL `CREATE TABLE` statements.  
- Columns mapped from Pandas data types to SQLite types (INTEGER, REAL, TEXT).  

---

## Data Engineering Process
1. **Data Cleaning:** Selected relevant columns for each table and preserved null values.  
2. **Data Structuring:** Split the dataset into three separate DataFrames (Crashes, Vehicles, Participants) and saved as CSVs.  
3. **Metadata Generation:** Created a summary CSV with column names, data types, non-null counts, and unique values for auditing.  
4. **Data Loading:** Inserted cleaned data into SQLite while maintaining primary and foreign key constraints.  

---

## ER Diagram / Schema
Visual representation of table relationships:  
**Crashes → Vehicles → Participants**  
*(Include an image of the ER diagram in the `visuals` folder.)*

---

## SQL Analysis: 20 Key Questions
Sample insights extracted using SQL queries:  

1. Total crashes per year  
2. Crashes with level-1 severity by year  
3. Top 5 counties with the highest number of crashes  
4. Average posted speed limit for crashes  
5. Crashes by light conditions  
6. Intersection-related crashes in 2023 and 2024  
7. Vehicles involved per year  
8. Most frequently involved vehicle types  
9. Vehicles found speeding per year  
10. Emergency vehicle involvement  
11. Hit-and-run incidents  
12. Gender distribution of participants  
13. Average age by crash severity  
14. Participants per injury severity level  
15. Safety equipment usage percentage  
16. Valid driver license statistics  
17. Alcohol-related crashes and average severity  
18. Crashes under different weather conditions  
19. Proportion of crashes on roads ≥ 55 mph  
20. Average crashes on weekdays vs weekends  

*All queries executed using Python and SQLite.*

---

## Project Structure
oregon-crash-db/
│
├─ notebooks/
│ ├─ Data_Cleaning.ipynb
│ ├─ SQL_Queries.ipynb
│
├─ data/
│ ├─ Crashes.csv
│ ├─ Vehicles.csv
│ └─ Participants.csv
│
├─ visuals/
│ └─ ER_Diagram.png
│
└─ README.md

## Future Work
- Apply **predictive ML models** for high-risk crash forecasting.  
- Extend analysis to **temporal and spatial patterns**.  
- Develop an **interactive dashboard** for visualization and reporting.  [DBintro - Project Milestone-3 Submission - Pooja.docx](https://github.com/user-attachments/files/23683440/DBintro.-.Project.Milestone-3.Submission.-.Pooja.docx)
[DBintro - Project Milestone-2 Submission - Pooja.docx](https://github.com/user-attachments/files/23683439/DBintro.-.Project.Milestone-2.Submission.-.Pooja.docx)
[DBintro - Project Milestone-1 Submission - Pooja.docx](https://github.com/user-attachments/files/23683437/DBintro.-.Project.Milestone-1.Submission.-.Pooja.docx)
