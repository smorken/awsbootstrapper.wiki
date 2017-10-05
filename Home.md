AWSBootStrapper is a python script for automating EC2 and S3 computation tasks. This script is based on (and requires) the boto3 package.

Links:

 [boto3 on pypi ](https://pypi.python.org/pypi/boto3)

 [boto3 documentation](https://boto3.readthedocs.io/en/latest/) 

When running this script locally it derives AWS permissions from your AWS access key http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html 
In windows setting the environment variables “AWS_ACCESS_KEY_ID” and “AWS_SECRET_ACCESS_KEY” with the values for your AWS access key will allow boto3 to interact with AWS using your credentials.

Manifest file
The manifest file describes the instance commands and S3 documents.  It consists of the S3 Section and the InstanceJobs sections. 
