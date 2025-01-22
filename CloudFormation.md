https://app.pluralsight.com/hands-on/labs/877c3a76-d3a1-496f-b51c-e7d693c4b42e?originUrl=https%3A%2F%2Fapp.pluralsight.com%2Fsearch%2F


Steps:
1) click on CodeCommit
2) create repository
3) you can add any [Code File](https://github.com/linuxacademy/content-IAC-on-AWS-with-Cloudformation/blob/main/Lab1/lab1_s3.yml) to this repository, add email address and commit. This will come under Code page. This example is of 

_**This CloudFormation template creates an Amazon S3 bucket with several custom configurations.**_

Once this step is done, it looks like this

<img width="764" alt="image" src="https://github.com/user-attachments/assets/339e4b87-d5a2-4c6f-84a2-58cd6c43f270" />

4) serviceroles needs to be there: one for codepipeline, other for cloudformation.
create cloudformation servicerole and attach s3 policy with it

5) Now go to CodePipeline and "create Pipeline" and there _**it will create a new servicerole there itself.**_
 
<img width="757" alt="image" src="https://github.com/user-attachments/assets/dfe89a04-ae39-42c0-a71e-4ddafa3b5b5e" />

Below option will select code provider - CodeCommit which is awesome

<img width="803" alt="image" src="https://github.com/user-attachments/assets/4543d2d5-16cd-40c3-9513-3208fcb9deb0" />

<img width="536" alt="image" src="https://github.com/user-attachments/assets/6588adcb-edb5-4a0b-b355-de8ab655b669" />

note that CloudWatch automatically trigger the pipeline whenever there is any change in the CodeCommit repository as shown in the above screenshot.

_**Deploy Provider**_

<img width="736" alt="image" src="https://github.com/user-attachments/assets/b8c406f2-9ea3-4f6d-bd93-261ddbf12f81" />

<img width="536" alt="image" src="https://github.com/user-attachments/assets/05d2b5e0-7c99-4883-9932-df6cf1fb0e3c" />

<img width="719" alt="image" src="https://github.com/user-attachments/assets/4f87c2c5-ef7e-45a7-8e63-07a11ecdc52f" />

This is how it looks like:-
<img width="794" alt="image" src="https://github.com/user-attachments/assets/0f47f11b-70e1-40e0-9d51-6c18df5be97b" />

<img width="960" alt="image" src="https://github.com/user-attachments/assets/9cb68823-3f03-46cb-9d53-94277adbb04e" />




_**Demo:**_

<img width="893" alt="image" src="https://github.com/user-attachments/assets/a8597266-ca8f-40dc-94f1-fbc124a424c3" />




<img width="535" alt="image" src="https://github.com/user-attachments/assets/6b2a2693-b843-431e-bc4d-47b88cd2317e" />
<img width="533" alt="image" src="https://github.com/user-attachments/assets/53638b1f-3d96-4b1d-8fc1-0462b49e9e0b" />
<img width="532" alt="image" src="https://github.com/user-attachments/assets/24576953-21c2-4b1c-806b-1c7c425e3758" />


<u>_**Example Below**_


AWSTemplateFormatVersion: '2010-09-09'
Description: CloudFormation template for a project using DynamoDB, EC2, Step Functions, RDS, S3, and AWS Glue.

Parameters:

  EC2InstanceType:

    Type: String

    Default: t2.micro
    Description: Type of EC2 instance

  RDSDBName:

    Type: String
    Default: mydatabase
    Description: Name of the RDS database

  DynamoDBTableName:

    Type: String
    Default: MyDynamoDBTable
    Description: Name of the DynamoDB table

Resources:
  S3Bucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: !Sub "${AWS::StackName}-data-bucket"

  DynamoDBTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: !Ref DynamoDBTableName
      AttributeDefinitions:
        - AttributeName: Id
          AttributeType: S
      KeySchema:
        - AttributeName: Id
          KeyType: HASH
      BillingMode: PAY_PER_REQUEST

  RDSInstance:
    Type: AWS::RDS::DBInstance
    Properties:
      DBInstanceIdentifier: !Sub "${AWS::StackName}-rds-instance"
      DBName: !Ref RDSDBName
      AllocatedStorage: 20
      DBInstanceClass: db.t2.micro
      Engine: mysql
      MasterUsername: admin
      MasterUserPassword: password123 # Use Secrets Manager in real scenarios

  GlueJob:
    Type: AWS::Glue::Job
    Properties:
      Name: !Sub "${AWS::StackName}-glue-job"
      Role: !GetAtt GlueServiceRole.Arn
      Command:
        Name: glueetl
        ScriptLocation: !Sub "s3://${S3Bucket}/scripts/glue-script.py"
        PythonVersion: 3

  GlueServiceRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: glue.amazonaws.com
            Action: sts:AssumeRole
      ManagedPolicyArns:
        - arn:aws:iam::aws:policy/service-role/AWSGlueServiceRole

  StepFunctionStateMachine:
    Type: AWS::StepFunctions::StateMachine
    Properties:
      DefinitionString:
        Fn::Sub: |
          {
            "Comment": "Example Step Function",
            "StartAt": "Task1",
            "States": {
              "Task1": {
                "Type": "Task",
                "Resource": "arn:aws:lambda:REGION:ACCOUNT_ID:function:ExampleFunction",
                "End": true
              }
            }
          }
      RoleArn: !GetAtt StepFunctionRole.Arn

  StepFunctionRole:
    Type: AWS::IAM::Role
    Properties:
      AssumeRolePolicyDocument:
        Version: "2012-10-17"
        Statement:
          - Effect: Allow
            Principal:
              Service: states.amazonaws.com
            Action: sts:AssumeRole
      Policies:
        - PolicyName: StepFunctionPolicy
          PolicyDocument:
            Version: "2012-10-17"
            Statement:
              - Effect: Allow
                Action: "lambda:InvokeFunction"
                Resource: "*"

  EC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: !Ref EC2InstanceType
      KeyName: MyKeyPair # Replace with your key pair
      ImageId: ami-0abcdef1234567890 # Replace with a valid AMI ID
      Tags:
        - Key: "Name"
          Value: "MyProjectEC2Instance"

Outputs:
  S3BucketName:
    Description: Name of the S3 bucket
    Value: !Ref S3Bucket

  DynamoDBTable:
    Description: Name of the DynamoDB table
    Value: !Ref DynamoDBTableName

  RDSInstanceEndpoint:
    Description: Endpoint of the RDS instance
    Value: !GetAtt RDSInstance.Endpoint.Address

  GlueJobName:
    Description: Name of the Glue Job
    Value: !Ref GlueJob
