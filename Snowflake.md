https://app.pluralsight.com/ilx/video-courses/b942483a-dce7-4efc-b05c-3c10d55a24a7/f5322bec-4a2b-40d7-bf35-08be103da3e6/bf630b8a-1452-4a7b-bd77-441ed05358a5

from above site, need to see demo again and take all screenshots
---

Clone it and get complete project on your laptop on any IDE


---
git clone https://github.com/Ian-Fogelman/PS-SnowPro-Advanced-Data-Engineer-Data-Movement.git

<img width="481" alt="image" src="https://github.com/user-attachments/assets/c849ac30-f772-4d80-8e70-ba3ea1a69f48" />

<img width="863" alt="image" src="https://github.com/user-attachments/assets/72e2f419-42ab-410e-a12f-b40a9c3b574d" />

<img width="899" alt="image" src="https://github.com/user-attachments/assets/bb4171b6-6191-4a61-b985-2d854a6eca46" />

<img width="808" alt="image" src="https://github.com/user-attachments/assets/1205775f-ace3-40e1-b948-b3aa7a5e442e" />

<img width="646" alt="image" src="https://github.com/user-attachments/assets/77b52688-c311-4c9b-8aad-4ad4890ba116" />

<img width="905" alt="image" src="https://github.com/user-attachments/assets/c23bc074-d00e-40bc-82ac-7dc33f15df24" />

<img width="662" alt="image" src="https://github.com/user-attachments/assets/afc4ad5d-48d8-4554-a31d-6d75259b5601" />

<img width="676" alt="image" src="https://github.com/user-attachments/assets/5490dbdb-7e41-4cf2-84fe-f915f420b999" />

<img width="629" alt="image" src="https://github.com/user-attachments/assets/7c6c7bbc-42bd-410a-86f2-4bb817735cf2" />




<u>**Snowflake vs Redshift**

* separate storage and compute. More flexible and cost effective.
* snowflake is more than traditional data warehouse.
* superior performance especially for complex queries.
* better support on real time streaming data.
* quick scalability.
* redshift is better when whole ecosystem is tightly coupled with AWS native services.
* **you don't need to explicitly define partitions in Snowflake**


Certainly! I'll provide you with an example of how to set up and use Snowpipe to automatically load data from Amazon S3 into Snowflake. This process involves several steps, including SQL commands in Snowflake and some AWS configuration. Here's a step-by-step guide:
1.	First, let's create a table in Snowflake to receive the data:

-- Create the target table
CREATE OR REPLACE TABLE my_table (
    id INT,
    name STRING,
    email STRING,
    created_at TIMESTAMP_NTZ
);



2.	Next, create a file format that matches your data in S3:
-- Create a file format for CSV files
CREATE OR REPLACE FILE FORMAT my_csv_format
    TYPE = CSV
    FIELD_DELIMITER = ','
    SKIP_HEADER = 1
    NULL_IF = ('NULL', 'null')
    EMPTY_FIELD_AS_NULL = TRUE;



3.	Create a stage that points to your S3 bucket:
-- Create an external stage
CREATE OR REPLACE STAGE my_s3_stage
    URL = 's3://your-bucket-name/path/to/data/'
    CREDENTIALS = (AWS_KEY_ID = 'your_aws_key_id' AWS_SECRET_KEY = 'your_aws_secret_key')
    FILE_FORMAT = my_csv_format;




4.	Create a pipe to automatically ingest data:
-- Create a Snowpipe
CREATE OR REPLACE PIPE my_snowpipe
    AUTO_INGEST = TRUE
    AS
    COPY INTO my_table
    FROM @my_s3_stage
    FILE_FORMAT = my_csv_format;



5.	Retrieve the SQS queue ARN for the pipe:
SHOW PIPES;
Look for the notification_channel column in the output. This is the SQS queue ARN you'll need for the next step.


6.	In AWS, set up an S3 event notification: 
o	Go to your S3 bucket
o	Under Properties, find Event Notifications
o	Create a new notification
o	Choose the event type (typically "All object create events")
o	Set the destination to the SQS queue ARN you got from Snowflake



7.	To manually load existing files in the stage, you can use:
-- Load any existing files
ALTER PIPE my_snowpipe REFRESH;



8.	To monitor the pipe's operation:
-- Check pipe status
SELECT SYSTEM$PIPE_STATUS('my_snowpipe');

-- View copy history
SELECT * FROM TABLE(INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME=>'MY_TABLE',
    START_TIME=> DATEADD(HOURS, -1, CURRENT_TIMESTAMP())));


Here are some additional notes:
•	Replace 'your-bucket-name/path/to/data/', 'your_aws_key_id', and 'your_aws_secret_key' with your actual S3 and AWS credentials.
•	For better security, consider using Snowflake's storage integration feature instead of directly providing AWS credentials.
•	The table structure (my_table) should match your actual data schema.
•	The file format (my_csv_format) should match your actual file format in S3.
•	Snowpipe will automatically ingest new files as they are added to the specified S3 path.


This setup creates a Snowpipe that will automatically load data into your Snowflake table whenever new files are added to the specified S3 bucket. The process is near real-time, typically with only a few minutes of latency.

<img width="680" alt="image" src="https://github.com/user-attachments/assets/962dc19c-c7ef-4a71-aebd-fb380590b297" />

<img width="680" alt="image" src="https://github.com/user-attachments/assets/867147b3-25f9-47fc-9e0d-f5c7b13bc382" />

<img width="463" alt="image" src="https://github.com/user-attachments/assets/1265348a-208a-4fb4-a3c1-ec3ab90f3049" />

<img width="472" alt="image" src="https://github.com/user-attachments/assets/ba77e1dd-c31d-4f1a-bf82-8fa5d199610f" />

Snowflake Internal Tables:-
---
<img width="512" alt="image" src="https://github.com/user-attachments/assets/e78f3988-8e86-4137-bde3-2afec5944d9f" />

<img width="815" alt="image" src="https://github.com/user-attachments/assets/47597d74-bf73-48d5-9264-4665bc406bbe" />

<img width="602" alt="image" src="https://github.com/user-attachments/assets/aee50060-56d0-442c-9524-f1db94e080b6" />

above link will load entirer json data in multiple lines rather than just 1 line

output below
---
<img width="680" alt="image" src="https://github.com/user-attachments/assets/4f5cfd62-aecb-4bbc-a148-6e1ec79dcc25" />


<img width="516" alt="image" src="https://github.com/user-attachments/assets/96afe6df-d70e-447d-a089-1ab4f175941d" />

result below:-
--
<img width="648" alt="image" src="https://github.com/user-attachments/assets/2f978f38-23ea-4ff5-8aa5-5ae8a7bca4aa" />

InferSchema, very important
---

<img width="607" alt="image" src="https://github.com/user-attachments/assets/c01702c9-349b-41db-be9e-774d5f636137" />

<img width="238" alt="image" src="https://github.com/user-attachments/assets/5f26d6c0-7dd3-45ec-8c90-fe630c321b46" />

Querying a parquet file directly:-
---
<img width="323" alt="image" src="https://github.com/user-attachments/assets/253a138b-5419-4b8c-9d66-cab81a0fff30" />

Lets load the above data into a table
---
note that one function is used to check JSON field if all good or not. if any issue is there in JSON data, it will throw an error:-

<img width="794" alt="image" src="https://github.com/user-attachments/assets/f10ca702-acbb-4029-aa83-69b3cf4822e6" />

<img width="430" alt="image" src="https://github.com/user-attachments/assets/0450b011-e0c4-4624-b264-67b673d3d255" />


<img width="745" alt="image" src="https://github.com/user-attachments/assets/c51d33cc-9c9e-4cd0-aae4-746300718121" />


both dot notation and bracket notations work same . and []

<img width="704" alt="image" src="https://github.com/user-attachments/assets/ff5b0265-dd18-49e5-98ad-8035b2f107af" />



