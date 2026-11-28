# Hospital-Lab-Data-Analysis-SQL
Analyzed multi-hospital lab results using SQL to identify testing volumes and data quality issues.
I analyzed a dataset of 1,500 medical lab results across three different hospitals. The goal was to assess data quality (missing values) and calculate accurate clinical averages.

🛠️ Tools Used
SQL (SQLite)
SQLiteOnline
Key Insights
**1. Hospital Testing Volume**

I calculated the total number of tests performed at each hospital to compare their workloads.

Hospital_A: 502 tests
Hospital_B: 479 tests
Hospital_C: 519 tests
<img width="633" height="453" alt="Capture 2" src="https://github.com/user-attachments/assets/c2265ffc-e375-486a-a783-c3f3e914c2ae" />

**2. Average Cholesterol (mg/dL)**

After filtering out mixed units and missing values, the accurate average cholesterol level for patients measured in mg/dL is 202.03 mg/dL, which indicates a slightly elevated average across the patient base.
<img width="555" height="360" alt="Capture 3" src="https://github.com/user-attachments/assets/37c97541-6723-4e0e-8a94-aecc7ed81e27" />

**3.What is the average test value for Cholesterol?**

<img width="711" height="419" alt="Capture 4" src="https://github.com/user-attachments/assets/b8e778d2-3464-4627-aa7a-6b746b04078b" />


**4. CTE (Common Table Expression) for Clean Aggregation**

I used a WITH statement to create a temporary table that calculated the total tests and average cholesterol per hospital, then rounded the results and sorted them.

<img width="686" height="583" alt="Portfolio5" src="https://github.com/user-attachments/assets/73445ead-ff15-40d8-aab3-6ba6bec8d5a4" />


**5. Window Functions for Ranking**

I used the ROW_NUMBER() window function to rank glucose test values within each hospital. This is useful for identifying the highest and lowest values in specific categories.


<img width="732" height="600" alt="pORTFOLIO6" src="https://github.com/user-attachments/assets/065ba4b8-abf1-4b28-ace8-aa627784976c" />

