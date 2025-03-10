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


RUNNING_TOTAL
---
<img width="494" alt="image" src="https://github.com/user-attachments/assets/089e0cc1-f96b-4d2b-8d84-79c3b9a600a8" />

<img width="855" alt="image" src="https://github.com/user-attachments/assets/a6a05701-917b-4dd3-8822-f2a1bbed2358" />

ROW_NUMBER
---
<img width="488" alt="image" src="https://github.com/user-attachments/assets/f7cb8c15-29cf-43e1-8ef2-4e8fd81c9ab9" />

<img width="872" alt="image" src="https://github.com/user-attachments/assets/72ee1c75-fdc4-45fb-9654-0d6189bb666c" />

RANK()
---
<img width="467" alt="image" src="https://github.com/user-attachments/assets/e311cc16-dfc6-44ba-82ef-ecf21809a50b" />

<img width="654" alt="image" src="https://github.com/user-attachments/assets/d5e90e7c-5fa6-4e71-ae30-50b087acd730" />

Dense Rank()
---
<img width="538" alt="image" src="https://github.com/user-attachments/assets/bd1b2f75-c35d-4fea-b7c1-6b004bce4ea9" />

<img width="701" alt="image" src="https://github.com/user-attachments/assets/32ff2222-9dd5-4ac2-a88e-bdcb1042ec09" />


Lag function
---
<img width="587" alt="image" src="https://github.com/user-attachments/assets/8e792295-6ea9-49ce-a5eb-0da0b2c7b2a9" />

<img width="637" alt="image" src="https://github.com/user-attachments/assets/b06a3584-13bf-4a74-96c0-f70b8b825275" />

Lead Function (LEAD)
---
<img width="528" alt="image" src="https://github.com/user-attachments/assets/cbc3bfa0-523a-421d-a227-c86348e9159a" />

<img width="638" alt="image" src="https://github.com/user-attachments/assets/fb28a158-347b-4907-8c41-ced71aaa6143" />


First and Last Value
---
<img width="550" alt="image" src="https://github.com/user-attachments/assets/f706f0f9-03f6-4338-aeec-3f33f6e9e0d9" />

<img width="659" alt="image" src="https://github.com/user-attachments/assets/7b9881b3-7c17-4d45-9fca-a39a0b8a1330" />


MOVING AVERAGE()
---
<img width="455" alt="image" src="https://github.com/user-attachments/assets/da2fdc8e-561a-4466-a8fe-2bb45866e243" />


<img width="686" alt="image" src="https://github.com/user-attachments/assets/805f7868-41f3-4b02-9872-c2b4a183309c" />


other windows functions
---
count()
min()
max()

variance()
VAR_SAMP(AMOUNT) OVER(PARTITION BY CUSTOMER_CODE ORDER BY EARNING_DATE)

STDDEV_SAMP(AMOUNT) OVER(PARTITION BY CUSTOMER_CODE ORDER BY EARNING_DATE)





