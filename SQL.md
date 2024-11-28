<ins>_**Window Functions**_</ins>

unlike aggregate functions, which collapse data into a single result, window functions **<ins>preserve the rows</ins>** of your table.

<u>PARTITION BY</u>: 

Think of this as creating mini-groups within your data. If you’re calculating a running total by department, PARTITION BY department would ensure that each department’s total is calculated separately.

<u>OVER(): 

This is the special sauce that turns an ordinary function into a window function. It defines the window or set of rows over which the function operates.

<u>**Common Use Cases:**</u>

* <u>Running Totals:</u> Summing values across rows in a sequence, like cumulative sales.
* <u>Ranking:</u> Assigning a rank or position to rows based on some criteria, such as sales figures.
* <u>Moving Averages:</u> Calculating averages over a specific range of rows, useful in time series analysis.

![image](https://github.com/user-attachments/assets/cbfb5ba6-e072-49b2-9187-8e3933565adf)

<u>Ranking Functions


* ROW_NUMBER(): Assigns a unique sequential integer to rows within a partition. It’s useful for tasks like numbering orders placed by a customer.

* RANK() and DENSE_RANK(): These functions rank rows based on a specified order. The difference between them? RANK() will leave gaps in the ranking sequence if there are ties, whereas DENSE_RANK() does not. For example, you might rank employees within departments by salary using RANK() OVER (PARTITION BY department ORDER BY salary DESC).

* NTILE(): Distributes rows into a specified number of roughly equal groups, useful for dividing data into quartiles or deciles. For example, NTILE(4) OVER (ORDER BY salary) would assign each row to one of four salary quartiles.

<u>**Example 1:-**

<img width="383" alt="image" src="https://github.com/user-attachments/assets/b044a3a6-2f0e-477f-b350-14f1470cf7b1">

<u>**RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS dept_ranking,**

<img width="472" alt="image" src="https://github.com/user-attachments/assets/77bcdac4-b361-48eb-87b5-b70d33a9cfbf">

<u>**Example 2**

CREATE TABLE emp (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);

INSERT INTO emp (emp_id, emp_name, department, salary)
VALUES
    (1, 'Alice', 'IT', 50000),
    (2, 'Bob', 'IT', 60000),
    (3, 'Charlie', 'IT', 55000),
    (4, 'David', 'SCIENCE', 45000),
    (5, 'Emily', 'SCIENCE', 52000),
    (6, 'Frank', 'SCIENCE', 48000),
    (7, 'Grace', 'SCIENCE', 55000),
    (8, 'Henry', 'HR', 40000),
    (9, 'Isabella', 'FINANCE', 65000),
    (10, 'Jack', 'MARKETING', 58000);


select emp_id, emp_name, department, salary, 
  rank() over (partition by department order by salary desc) as rank_
  from emp

<img width="730" alt="image" src="https://github.com/user-ttachments/assets/a9841fea-a342-4ae1-bf3a-eae3d3d47ae4">

<img width="748" alt="image" src="https://github.com/user-attachments/assets/d494293d-e441-4df5-a0a2-40bba38ed386">

One thing to be noted here is that since partition by is done on department, when result comes, department is automatically sorted.

**SELECT**
    **emp_id,**
    **emp_name,**
    **department,**
    **salary**
**FROM (**
    **SELECT**
        **emp_id,**
        **emp_name,**
        **department,**
        **salary,**
        **RANK() OVER (PARTITION BY department ORDER BY salary DESC) AS rank_**
    **FROM**
        **emp**
**) AS ranked_emp**
**WHERE**
    **rank_ = 1;**

<img width="656" alt="image" src="https://github.com/user-attachments/assets/9428e77e-a972-4d89-aba3-1592cfdd46ff">


