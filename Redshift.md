https://docs.aws.amazon.com/redshift/latest/dg/r_CREATE_TABLE_examples.html


create table myevent(
eventid int,
eventname varchar(200),
eventcity varchar(30))
diststyle even;

_**select "column", type, encoding, distkey, sortkey**_
_**from pg_table_def where tablename = 'myevent';**_

<img width="397" alt="image" src="https://github.com/user-attachments/assets/b7e8451e-543f-49be-900c-a80aab56cdf7">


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



**Case insensitive column creation and querying it:-**

_create table T1 (_
  _col1 Varchar(20) collate case_insensitive_
 _);_
            
insert into T1 values ('bob'), ('john'), ('Tom'), ('JOHN'), ('Bob');

<img width="248" alt="image" src="https://github.com/user-attachments/assets/150281f8-2bdf-4a0c-8484-2120d7d096b8">

<img width="437" alt="image" src="https://github.com/user-attachments/assets/38107283-0fa7-46ac-baff-731dfe9d8c8d">

<img width="347" alt="image" src="https://github.com/user-attachments/assets/24aca93d-3475-479b-816a-4076c8eca754">

<img width="397" alt="image" src="https://github.com/user-attachments/assets/f65f03e1-c415-4f65-a014-be41aa4dcff0">

<img width="472" alt="image" src="https://github.com/user-attachments/assets/c4c9a39f-ffe9-4a37-b15f-8213ddbd3aa9">

<img width="515" alt="image" src="https://github.com/user-attachments/assets/c0425f89-0be8-49c2-8cf7-626905ebff78">


<img width="476" alt="image" src="https://github.com/user-attachments/assets/ca9da7a3-a64f-408f-b03c-9c2689cc983a">


<img width="316" alt="image" src="https://github.com/user-attachments/assets/28d81fec-c31e-490a-8d17-f3d7ecd87451">

<img width="494" alt="image" src="https://github.com/user-attachments/assets/49bd1a6c-7197-4d4a-8fc7-7540ab52abcc">

<img width="343" alt="image" src="https://github.com/user-attachments/assets/86bc5b9c-2130-4428-a4ff-a2285c68fda0">

# **Best Practice**

* If recent data is queried most frequently, specify the timestamp column as the leading column for the sort key.
* If you do frequent range filtering or equality filtering on one column, specify that column as the sort key.
* Amazon Redshift can skip reading entire blocks of data for that column. It can do so because it tracks the minimum and maximum column values stored on each block and can skip blocks that don't apply to the predicate range.
* **Keep your larger fact tables in Amazon S3** and your smaller dimension tables in Amazon Redshift, as a best practice
* Amazon Redshift stores columnar data in 1 MB disk blocks.
* A compound sort key is more efficient when query predicates use a prefix, which is a subset of the sort key columns in order. COMPOUND is recommended when you update your tables regularly with INSERT, UPDATE, or DELETE operations.
* An INTERLEAVED sort key can use a maximum of eight columns
* VACUUM REINDEX takes significantly longer than VACUUM FULL because it makes an additional pass to analyze the interleaved sort keys.
* The sort and merge operation can take longer for interleaved tables because the interleaved sort might have to rearrange more rows than a compound sort.
* An interleaved sort is more effective with large tables. Sorting is applied on each slice. Thus, an interleaved sort is most effective when a table is large enough to require multiple 1 MB blocks per slice
* When sorting on a single column, an interleaved sort might give better performance than a compound sort if the column values have a long common prefix





<img width="532" alt="image" src="https://github.com/user-attachments/assets/44dccca0-0098-45ba-93b9-f24136ef56e9">

<img width="166" alt="image" src="https://github.com/user-attachments/assets/6a6d8cfa-b740-4baf-8690-c0c015c03848">

When migrating Amazon Redshift provisioned clusters to Amazon Redshift Serverless, Redshift converts tables with interleaved sort keys and DISTSTYLE KEY to compound sort keys.


