Deploying an S3 Bucket Using Terraform
Introduction
In this lab, you will learn how to use Terraform to launch an S3 bucket. You will use a simple Terraform root folder named Terraform that includes a main.tf file. By the end of the lab, you will have a better understanding of how to deploy an S3 bucket using Terraform.
Solution
Log in to the server using the Cloud Server Terraform-Controller credentials provided:
ssh cloud_user@<Terraform-Controller>
Create the Directory Structure for the Terraform Project
1.	Check that Terraform is installed and disregard any warning that the version may be out of date:

terraform -version

3.	Create the Terraform directory:

mkdir Terraform

5.	Move to the new directory:

cd Terraform

7.	Create the main.tf file:
8.	touch main.tf
Write Your Terraform Code
1.	Open the main.tf file:
2.	vim main.tf
Note: When copying and pasting code into Vim from the lab guide, first enter :set paste (and then i to enter insert mode) to avoid adding unnecessary spaces and hashes. To save and quit the file, press Escape followed by :wq. To exit the file without saving, press Escape followed by :q!.
3.	Press i to enter Insert mode, and add the following code to the file:
4.	provider "aws" {
5.	  region = "us-east-1"
6.	}
7.	
8.	resource "aws_s3_bucket" "my_bucket" {
9.	  bucket = "my-terraform-bucket"  # Change this to your desired bucket name
10.	}
11.	Edit the S3 bucket name my-terraform-bucket to be globally unique.
12.	To save and quit the file, press Escape followed by :wq.
Deploy Your Code and Verify Resources Were Launched in AWS
1.	Initialize the backend (this may take a couple minutes):
2.	terraform init
3.	Ensure the configuration is valid:
4.	terraform validate
5.	Review the actions to be performed when the code is deployed and observe that we plan to add an S3 Bucket:
6.	terraform plan
7.	Deploy the code:
8.	terraform apply -auto-approve
9.	Log in to the AWS Management Console using the AWS Account credentials provided.
10.	Navigate to S3, and you should see that a bucket was created.
11.	Tear down the infrastructure:
12.	terraform destroy -auto-approve
Conclusion
Congratulations — you've completed this hands-on lab!
