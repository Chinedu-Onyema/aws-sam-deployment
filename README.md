# Building & Deploying Serverless Applications with AWS SAM

This a comprehensive walkthrough for setting up, building, local testing, and deploying serverless applications using the AWS Serverless Application Model (AWS SAM) inside a GitHub Codespaces environment.

### PDF GUIDE: [AWS SERVERLESS APPLICATION MODEL.pdf](https://github.com/user-attachments/files/32160039/AWS.SERVERLESS.APPLICATION.MODEL.pdf)

### WATCH VIDEO WALKTHROUGH HERE: https://youtu.be/munljSlhK1w


## OVERVIEW & KEY CONCEPTS

AWS SAM is an open-source framework extending AWS CloudFormation to simplify defining serverless infrastructure (Lambda functions, API Gateways, DynamoDB tables, etc.) using shorthand YAML/JSON configurations.


## PREREQUISITES
An active AWS Account with IAM user programmatic access (Access Key ID & Secret Access Key).

A GitHub Account to launch GitHub Codespaces.


## STEP-BY-STEP IMPLEMENTATION

### Phase 1: Environment Setup in GitHub Codespaces

1) Create a GitHub repository named aws-sam-deployment or any name of your choice and open a GitHub Codespaces on main.


2) Install the AWS SAM CLI in the Codespaces terminal:

   <PRE>curl -L https://github.com/aws/aws-sam-cli/releases/latest/download/aws-sam-cli-linux-x86_64.zip -o aws-sam-cli-linux-x86_64.zip</PRE>
   <PRE>unzip aws-sam-cli-linux-x86_64.zip -d sam-installation</PRE>
   <PRE>sudo ./sam-installation/install</PRE>
   <PRE>sam --version</PRE>


3) Install the AWS CLI:

   <PRE>curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"</PRE>
   <PRE>unzip awscliv2.zip</PRE>
   <PRE>sudo ./aws/install</PRE>
   <PRE>aws --version</PRE>


4) Clean up installation zip files:

   <PRE>rm aws-sam-cli-linux-x86_64.zip awscliv2.zip</PRE>



### Phase 2: AWS Authentication

1) Configure your AWS credentials:

   <PRE>aws configure</PRE>

   (Enter your AWS Access Key ID, AWS Secret Access Key, default region e.g., eu-north-1, and json output format).


2) Verify authentication identity:

   <PRE>aws sts get-caller-identity</PRE>


### Phase 3: Initializing the SAM Project

1) Initialize a new SAM project interactively:

   <PRE>sam init</PRE>


2) Select the following options during initialization prompts:

   Template source: 1 - AWS Quick Start Templates

   Application template: 1 - Hello World Example

   Runtime and package type: y (python3.14 & zip)

   X-Ray tracing: N

   CloudWatch Application Insights: N
  
   Structured Logging (JSON): y

   Project Name: Press Enter (defaults to sam-app)


### Phase 4: Project Structure Inspection

1) Organize environment files and navigate into the project:

   <PRE>mkdir AWS</PRE>
   <PRE>mv aws sam-installation AWS/</PRE>
   <PRE>cd sam-app</PRE>

   Key file functions:
   hello_world/app.py: Contains the actual Python Lambda handler function logic.
   template.yaml: Defines AWS infrastructure resources (Lambda function, API Gateway, and IAM execution role).


### Phase 5: Building & Containerized Compilation

1) To ensure dependencies compile cleanly without Python runtime mismatches between Codespaces and AWS Lambda, build using Docker containerization:

   <PRE>sam build --use-container</PRE>

   --use-container pulls an official AWS Elastic Container Registry (ECR) image that mirrors the AWS Lambda execution environment.


### Phase 6: Guided Deployment to AWS

1) Run guided deployment for initial configuration:

   <PRE>sam deploy --guided</PRE>


2) Allow the prompts to define stack configurations:

   Stack Name: sam-app

   AWS Region: Select your preferred region (e.g., eu-north-1)

   Confirm permissions for IAM role creation and API Gateway exposure.

   SAM will generate an samconfig.toml file for subsequent quick deployments (sam deploy).



## VERIFICATION & ENDPOINT TESTING

1) Open the AWS CloudFormation Console to observe the created stacks:
   sam-app: Main application stack managing the Lambda function, API Gateway, and IAM Role.
   aws-sam-cli-managed-default: Infrastructure stack managing SAM's S3 deployment artifact staging bucket.

2) Open the Amazon API Gateway Console (or AWS Lambda Configuration tab) in your target region.

3) Copy the generated API Stage Endpoint URL (e.g., https://<api-id>[.execute-api.eu-north-1.amazonaws.com/Prod/hello](https://.execute-api.eu-north-1.amazonaws.com/Prod/hello)).

4) Test the API in your browser or terminal:

   <PRE>curl https://<api-id>.execute-api.eu-north-1.amazonaws.com/Prod/hello</PRE>

   Expected Response:
   <PRE>{"message": "hello world"}</PRE>



## RESOURCE CLEANUP

1) To avoid ongoing charges, destroy all infrastructure resources managed by SAM:

   <PRE>sam delete</PRE>
