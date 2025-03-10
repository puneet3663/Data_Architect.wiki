[sample data ](https://github.com/puneet3663/AcgMsRepo/blob/main/sampledata/sample_data.csv)



Snowflake 
---
<img width="814" alt="image" src="https://github.com/user-attachments/assets/70bb635e-1230-46a1-a3a1-891f1ba198d3" />


SELECT CUSTOMER_CODE, EARNING_DATE, AMOUNT, SUM(AMOUNT) OVER(PARTITION BY CUSTOMER_CODE ORDER BY EARNING_DATE)  AS RUNNING_EARNING FROM 
MY_TABLE
ORDER BY CUSTOMER_CODE, EARNING_DATE`;

<img width="499" alt="image" src="https://github.com/user-attachments/assets/9abdc3a2-417d-4b62-96ea-144011e56aa3" />


<img width="627" alt="image" src="https://github.com/user-attachments/assets/032a259b-f93a-4f3e-8e0e-e07f5d75b4dd" />

QUALIFY
---
<img width="581" alt="image" src="https://github.com/user-attachments/assets/523b7297-6dde-4883-962e-ab3f604a86a0" />

<img width="497" alt="image" src="https://github.com/user-attachments/assets/065f5e5d-11ff-4ff7-8822-c1624046fff3" />



