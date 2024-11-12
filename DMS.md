DMS practical end to end
Steps:-
1)	Useful links:-
a.	https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_LogAccess.MySQL.BinaryFormat.html
b.	https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_WorkingWithParamGroups.Associating.html
c.	https://repost.aws/knowledge-center/enable-binary-logging-aurora

2)	Create 2 RDS, one is mysql and one is mariadb. MySQL is source and MariaDB is target.
3)	Create parameter group for the source else replication will not work at all. This is the most tricky concept.

![image](https://github.com/user-attachments/assets/0a9fceb3-357a-44c0-835d-50db38108911)
![image](https://github.com/user-attachments/assets/ce223dd6-3a11-4fe9-acae-306ac4bbae40)
 
 

4)	In source RDS, make sure that backup is enable else it will not work.
 
![image](https://github.com/user-attachments/assets/d5ce9748-30b4-4e07-94d4-aefcf69137b5)

5)	Below query should show log_bin = ON else repliction will not wor.
 
![image](https://github.com/user-attachments/assets/db1d15b2-4613-42ff-a7b7-fd9f59624d7e)


6)	Create endpoints, very easy as below
 
![image](https://github.com/user-attachments/assets/1a638381-11da-41da-b326-e4fae55919c0)


7)	Create replication instance easy as below. It has nothing to do with source or target. It is a standalone instance.
 
![image](https://github.com/user-attachments/assets/a8a7345e-e873-43c6-9636-52247bde4dad)


8)	Create a bucket name: preassessmentdmstask
9)	Create a custom policy for DMS, this is the mandatory step:-

![image](https://github.com/user-attachments/assets/6c6868fb-188f-4cec-a365-cb9c5c96e5ec)
 

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:DeleteObject",
                "s3:GetObject",
                "s3:PutObjectTagging"
            ],
            "Resource": [
                "arn:aws:s3:::preassessmentdmstask/*"
            ]
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:ListBucket",
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::preassessmentdmstask"
            ]
        }
    ]
}

10)	Attach above create policy to the below role:-
 
![image](https://github.com/user-attachments/assets/1c779b23-be9a-4c5a-9297-e2e4a7696bbd)


11)	Also add the trust relationships as below
 
![image](https://github.com/user-attachments/assets/86e92cde-ef3c-40fe-a989-a0f8caa33087)

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Allow",
            "Principal": {
                "Service": "dms.amazonaws.com"
            },
            "Action": "sts:AssumeRole"
        }
    ]
}



12)	In DMS, below configurations are mandatory else replication will not work. This took 3-4 days to understand
 
![image](https://github.com/user-attachments/assets/30e37f27-3be7-46c7-9456-d2a37678eb6e)


13)	Then create datamigration task as below. Here you will provide source target, username, password, source databasename. Before running it, you also need to create premigration assessment else it will not run.
 
![image](https://github.com/user-attachments/assets/45e35465-e7cd-41b0-8f4d-0746d575c0ab)


There would be many more configurations like below that can be considered while doing actual production deployment

 

 
![image](https://github.com/user-attachments/assets/925729b6-8fb6-4868-ae6b-72b0635f4b0f)
![image](https://github.com/user-attachments/assets/f806c798-4ecb-4b2e-abb2-d19d863fdf34)
![image](https://github.com/user-attachments/assets/d0e7ae17-19ea-4363-a93d-8467a7b9433f)
![image](https://github.com/user-attachments/assets/f79d029e-f34b-48a4-8d53-5808bf7a7734)
![image](https://github.com/user-attachments/assets/acc58ebe-af4a-43de-bcbc-dff12868ffec)
![image](https://github.com/user-attachments/assets/65b083b7-cf6f-4b8f-a259-973dfeae3f46)


 

 

   

Some advance level learning:-

Target table preparation mode
Choose how AWS DMS prepares tables at the target endpoint:
•	Do nothing – if the tables already exist at the target, they remain unaffected. Otherwise, AWS DMS creates new tables.
•	Drop tables on target – AWS DMS drops the tables, and creates new tables in their place.
•	Truncate - AWS DMS leaves the tables and their metadata in place, but removes the data from them.
Note: Do Nothing target preparation mode creates table if target table doesn't exist.

 
![image](https://github.com/user-attachments/assets/b116d5e4-525a-4313-95d3-705ead4f7470)
![image](https://github.com/user-attachments/assets/b36b2dc1-0246-456a-b09a-48209eea25b3)
![image](https://github.com/user-attachments/assets/2f0d91d7-69f7-4d05-87c2-42ea60e855cc)

 
 

Once saved below, you cannot change it

 
![image](https://github.com/user-attachments/assets/566a49a7-4a3c-4170-b038-79332888d20d)













Source and target endpoints – Make sure that you know what information and tables in the source database need to be migrated to the target database. AWS DMS supports basic schema migration, including the creation of tables and primary keys. However, AWS DMS doesn't automatically create secondary indexes, foreign keys, user accounts, and so on, in the target database


