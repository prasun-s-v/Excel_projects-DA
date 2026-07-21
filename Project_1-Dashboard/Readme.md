# Excel Salary Dashboard
<img width="800" height="333" alt="1_Salary_Dashboard_Final_Dashboard" src="https://github.com/user-attachments/assets/04f6efcd-49d4-4f6a-9569-13e3035b2cd4" />

## Introduction
#### This data jobs salary dashboard was created to help job seekers investigate salaries for their desired jobs and ensure they are being adequately compensated.
#### The data is from my Excel course, which provides a foundation in analyzing data using this powerful tool. The data contains detailed information on job titles, salaries, locations, and essential skills that are presented here.

## Dashboard File
#### My final dashboard is in [project1_Salary_Dashboard.xlsx]()


## Excel Skills Used
#### The following Excel skills were utilized for analysis:

  * 📉 Charts
  * 🧮 Formulas and Functions
  * ❎ Data Validation

## Data Jobs Dataset

#### The dataset used for this project contains real-world data science job information from 2023. The dataset is available via my Excel course, which provides a foundation for analyzing data using Excel. It includes detailed information on:

  * 👨‍💼 Job titles
  * 💰 Salaries
  * 📍 Locations
  * 🛠️ Skills

## Dashboard Build
### 📉 Charts
#### 📊 Data Science Job Salaries - Bar Chart
<img width="1336" height="867" alt="1_Salary_Dashboard_Chart1" src="https://github.com/user-attachments/assets/1561806f-18e9-45b4-97f7-bfe3eed0feec" />

  * 🛠️ Excel Features: Utilized bar chart feature (with formatted salary values) and optimized layout for clarity.
  * 🎨 Design Choice: Horizontal bar chart for visual comparison of median salaries.
  * 📉 Data Organization: Sorted job titles by descending salary for improved readability.
  * 💡 Insights Gained: This enables quick identification of salary trends, noting that Senior roles and Engineers are higher-paying than Analyst roles.

#### 🗺️ Country Median Salaries - Map Chart
<img width="800" height="430" alt="1_Salary_Dashboard_Country_Map" src="https://github.com/user-attachments/assets/ce6c0c9e-7659-4803-b96b-bd895624ab93" />

  * 🛠️ Excel Features: Utilized Excel's map chart feature to plot median salaries globally.
  * 🎨 Design Choice: Color-coded map to visually differentiate salary levels across regions.
  * 📊 Data Representation: Plotted median salary for each country with available data.
  * 👁️ Visual Enhancement: Improved readability and immediate understanding of geographic salary trends.
  * 💡 Insights Gained: Enables quick grasp of global salary disparities and highlights high/low salary regions.

### 🧮 Formulas and Functions
#### 💰 Median Salary by Job Titles
  ```
  =MEDIAN(
  IF(
      (jobs[job_title_short]=A2)*
      (jobs[job_country]=country)*
      (ISNUMBER(SEARCH(type,jobs[job_schedule_type])))*
      (jobs[salary_year_avg]<>0),
      jobs[salary_year_avg]
  )
  )
  ```
  * 🔍 Multi-Criteria Filtering: Checks job title, country, schedule type, and excludes blank salaries.
  * 📊 Array Formula: Utilizes MEDIAN() function with nested IF() statement to analyze an array.
  * 🎯 Tailored Insights: Provides specific salary information for job titles, regions, and schedule types.
  * 🔢 Formula Purpose: This formula populates the table below, returning the median salary based on job title, country, and type specified.

#### 🍽️ Background Table
<img width="265" height="220" alt="1_Salary_Dashboard_Screenshot1" src="https://github.com/user-attachments/assets/3189ed17-3b0f-4b4a-8ebc-55f89d98622a" />

#### 📉 Dashboard Implementation
<img width="1148" height="1214" alt="1_Salary_Dashboard_Job_Title" src="https://github.com/user-attachments/assets/85dfbf0a-2822-4328-9d35-e0676b417534" />

#### ⏰ Count of Job Schedule Type
```
=FILTER(J2#,(NOT(ISNUMBER(SEARCH("and",J2#))+ISNUMBER(SEARCH(",",J2#))))*(J2#<>0))
```
  * 🔍 Unique List Generation: This Excel formula below employs the FILTER() function to exclude entries containing "and" or commas, and omit zero values.
  * 🔢 Formula Purpose: This formula populates the table below, which gives us a list of unique job schedule types.

#### 🍽️ Background Table
<img width="195" height="119" alt="1_Salary_Dashboard_Screenshot2" src="https://github.com/user-attachments/assets/13e8522c-4bc4-4c7d-a0c8-74b0ddf5fe8b" />

#### 📉 Dashboard Implementation:
<img width="942" height="1212" alt="1_Salary_Dashboard_Type" src="https://github.com/user-attachments/assets/721cc4fa-6ebd-48bc-944d-75c972bac57b" />

### ❎ Data Validation
#### 🔍 Filtered List
* 🔒 Enhanced Data Validation: Implementing the filtered list as a data validation rule under the Job Title, Country, and Type option in the Data tab ensures:
  * 🎯 User input is restricted to predefined, validated schedule types
  * 🚫 Incorrect or inconsistent entries are prevented
  * 👥 Overall usability of the dashboard is enhanced

<img width="624" height="602" alt="1_Salary_Dashboard_Data_Validation" src="https://github.com/user-attachments/assets/c89518ad-93b1-4c8c-8085-0a30e603b5e3" />

## Conclusion
#### This project marks one of my first steps in applying Excel to real-world data analysis. I built an interactive salary dashboard using Excel charts, formulas, functions, and data validation to explore salary trends across different data-related job roles.
#### The dashboard enables users to compare median salaries based on job title, country, and employment type, making it easier to identify salary patterns and gain insights into the data job market. Through this project, I strengthened my understanding of Excel dashboards, data visualization, and analytical thinking while learning how to transform raw data into clear and actionable insights.


