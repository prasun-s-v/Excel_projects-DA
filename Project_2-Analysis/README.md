# Project 2 Analysis
## Introduction
#### As a former job seeker, I’ve always been surprised by the lack of data exploring the most optimal jobs and skills in the data science market. I set out to understand what skills top employers request and how to land more pay.

## Questions to Analyze
#### To understand the data science job market, I asked the following:

1. Do more skills get you better pay?
2. What’s the salary for data jobs in different regions?
3. What are the top skills of data professionals?
4. What’s the pay for the top 10 skills?

## Excel Skills Used
#### The following Excel skills were utilized for analysis:
  * 📊 Pivot Tables
  * 📈 Pivot Charts
  * 🧮 DAX (Data Analysis Expressions)
  * 🔍 Power Query
  * 💪 Power Pivot

## Data Jobs Dataset
#### The dataset used for this project contains real-world data science job information from 2023. The dataset is available via my Excel course, which provides a foundation for analyzing data using Excel.
#### It includes detailed information on:
  * 👨‍💼 Job titles
  * 💰 Salaries
  * 📍 Locations
  * 🛠️ Skills

## 1️⃣ Do more skills get you better pay?
### 🔍 Skill: Power Query (ETL)
#### 📥 Extract
* I first used Power Query to extract the original data (data_salary_all.xlsx) and create two queries:
  * 🗃️ First one with all the data jobs information.
  * 🔧 The second listing the skills for each job ID.

#### 🔄 Transform
* Then, I transformed each query by changing column types, removing unnecessary columns, cleaning text to eliminate specific words, and trimming excess whitespace.
  * 📊 data_jobs_all

    <img width="244" height="312" alt="2_Project_Analysis_Screenshot1" src="https://github.com/user-attachments/assets/39294654-c5e7-4bc3-b9d6-276631f3d56c" />
  * 🛠️ data_job_skills

    <img width="243" height="328" alt="data_jobs_skills" src="https://github.com/user-attachments/assets/8a9b3b4f-164a-4c65-a36c-e816e7eb109f" />

####  Load

* Finally, I loaded both transformed queries into the workbook, setting the foundation for my subsequent analysis.
  * 📊 data_jobs_all

    <img width="1916" height="649" alt="data_jobs_all" src="https://github.com/user-attachments/assets/7647a07b-9f85-4b07-ac4e-9b30901a74c8" />

  * 🛠️ data_job_skills

    <img width="1914" height="702" alt="data_jobs_skills_2" src="https://github.com/user-attachments/assets/aa717644-63e5-4594-b3e3-f493034a9e2b" />

### 📊 Analysis
#### 💡 Insights
  * 📈 There is a positive correlation between the number of skills requested in job postings and the median salary, particularly in roles like Senior Data Engineer and Data Scientist.
  
  * 💼 Roles that require fewer skills, like Business Analyst, tend to offer lower salaries, suggesting that more specialized skill sets command higher market value.

    <img width="874" height="537" alt="Do_more_skills" src="https://github.com/user-attachments/assets/cc1ca604-f562-4934-a4d3-9fe43c198754" />


### 🤔 So What
* This trend emphasizes the value of acquiring multiple relevant skills, particularly for individuals aiming for higher-paying roles.

## 2️⃣ What’s the salary for data jobs in different regions?
### 🧮 Skills: PivotTables & DAX
#### 📈Pivot Table
  * 🔢 I created a PivotTable using the Data Model I created with Power Pivot.
  * 📊 I moved the job_title_short to the rows area and salary_year_avg into the values area.
  * 🧮 Then I added new measure to calculate the median salary for United States jobs.
    ```
    =CALCULATE(
    MEDIAN(data_jobs_all[salary_year_avg]),
    data_jobs_all[job_country] = "United States")
    ```

### 🧮 DAX
  * To calculate the median year salary I used DAX.
    ```
    Median Salary := MEDIAN(data_jobs_all[salary_year_avg])
    ```

### 📊 Analysis
#### 💡 Insights
* 💼 Job roles like Senior Data Engineer and Data Scientist command higher median salaries both in the US and internationally, showcasing the global demand for high-level data expertise.

* 💰 The salary disparity between US and Non-US roles is particularly notable in high-tech jobs, which might be influenced by the concentration of tech industries in the US.

  <img width="1776" height="738" alt="Row_labels" src="https://github.com/user-attachments/assets/def5a1ff-3cd3-418a-888e-c81360b2ea19" />


### 🤔 So What
* These salary insights are important for planning and salary negotiations, helping professionals and companies align their offers with market standards while considering geographical variations.

## 3️⃣ What are the top skills of data professionals?
### 🔧 Skill: Power Pivot
#### 💪 Power Pivot
* 🔗 I created a data model by integrating the data_jobs_all and data_jobs_skills tables into one model.
* 🧹 Since I had already cleaned the data using Power Query; Power Pivot created a relationship between these two tables.

#### Data Model
* I created a relationship between my two tables using the job_id column.

  <img width="1788" height="1264" alt="data_relationship" src="https://github.com/user-attachments/assets/62d35f4d-ae68-4f3a-87d7-7656188474be" />

#### 📃 Power Pivot Menu
  * The Power Pivot menu was used to refine my data model and makes it easy to create measures.
     <img width="1918" height="742" alt="power_pivot" src="https://github.com/user-attachments/assets/29017e6c-6afe-4440-bc73-809b89c75535" />


### Analysis
#### 💡Insights
* 💻 SQL and Python dominate as top skills in data-related jobs, reflecting their foundational role in data processing and analysis.

* ☁️ Emerging technologies like AWS and Azure also show significant presence, underlining the industry's shift towards cloud services and big data technologies.

  <img width="759" height="513" alt="top_skills" src="https://github.com/user-attachments/assets/80b5fe78-5969-4634-89dd-214c0e75693e" />

### 🤔So What
* Understanding prevalent skills in the industry not only helps professionals stay competitive but also guides training and educational programs to focus on the most impactful technologies.

## 4️⃣ What’s the pay of the top 10 skills?
### 📊 Skill: Advanced Charts (Pivot Chart)
#### 📈 PivotChart
* I created a combo PivotChart to plot median salary and skill likelihood (%) from my PivotTable.
  * 🪙 Primary Axis: Median Salary (as a Clustered Column)
  * 👍 Secondary Axis: Skill Likelihood (as a Line with Markers)
* To customize the chart, I added a title axis title, removed the lines (skill likelihood), and changed the markers to diamonds.

### 📊 Analysis
#### 💡Insights
  * 💰 Higher median salaries are associated with skills like Python, Oracle, and SQL, suggesting their critical role in high-paying tech jobs.
  
  * 📉 Skills like PowerPoint and Word have the lowest median salaries and likelihood, indicating less specialization and demand in high-salary sectors.

    <img width="862" height="452" alt="top_pay_skills" src="https://github.com/user-attachments/assets/5391bc2a-22dd-4343-a3bb-2af60a02ac1e" />


### 🤔So What
* This chart highlights the importance of investing time in learning high-value skills like Python and SQL, which are evidently tied to higher paying roles, especially for those looking to maximize their salary in the tech industry.



## Conclusion
Through this project, I explored the 2023 data jobs market using Excel to analyze salary trends, in-demand skills, and regional differences across various data-related roles. Working with a real-world dataset, I used Power Query to clean and transform the data, Power Pivot to build a data model, DAX to create custom measures, and PivotTables and PivotCharts to present the findings in a meaningful way.

The analysis revealed that professionals with specialized skills—particularly Python, SQL, and cloud technologies—tend to earn higher median salaries. It also highlighted how salary levels vary across job roles and regions, providing valuable insights into the current data job market.

This project strengthened my understanding of Excel's advanced data analysis capabilities and gave me practical experience in transforming raw data into actionable insights through data modeling, analysis, and visualization.




    
