USERID is defined as the SORTKEY column and the DISTKEY column


select "column", type, encoding, distkey, sortkey from pg_table_def where tablename = 'users';
    
<img width="395" alt="image" src="https://github.com/user-attachments/assets/54ea87ea-3f0d-45aa-bf8c-5ab1b807fc4f">


_**Below code shows that userid is the best choice for DistKey**_

select slice, col, num_values as rows, minvalue, maxvalue from svv_diskusage where name='users' and col=0 and rows>0 order by slice, col;

<img width="320" alt="image" src="https://github.com/user-attachments/assets/2846b735-2a75-482b-96d6-d7e5b7d9a778">

there's a good chance that every slice participates in running a query that filters for a range of user IDs

_**If you select state as distkey, see the impact of it:-**_

<img width="435" alt="image" src="https://github.com/user-attachments/assets/f8333615-aeb3-48f4-a393-93b59e793833">

slice are not distributed properly. 

_**Now see the even distribution disadvantages without defining distkey and sortkey:-**_

<img width="512" alt="image" src="https://github.com/user-attachments/assets/39f8a053-cf7e-4d55-a107-46b9c5ccd738">

<img width="501" alt="image" src="https://github.com/user-attachments/assets/238c3305-032f-49e3-843f-5a665d44e22b">

