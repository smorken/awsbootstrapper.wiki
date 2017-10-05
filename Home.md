AWSBootStrapper is a set of python scripts for automating EC2 and S3 tasks. This script is based on (and requires) the boto3 package.

# Links:

 [boto3 on pypi ](https://pypi.python.org/pypi/boto3)

 [boto3 documentation](https://boto3.readthedocs.io/en/latest/) 

## Setup
When running this script locally it derives AWS permissions from your AWS [access key](http://docs.aws.amazon.com/general/latest/gr/managing-aws-access-keys.html )

In windows setting the environment variables “AWS_ACCESS_KEY_ID” and “AWS_SECRET_ACCESS_KEY” with the values for your AWS access key will allow boto3 to interact with AWS using your credentials.

The scripts require 2 arguments

## Manifest file path
The manifest file describes the instance commands to run and S3 documents
manifest file documentation

## Instance Config file path
The instance config file contains boto3 configuration for launching instances via the boto3 [create_instances](http://boto3.readthedocs.io/en/latest/reference/services/ec2.html#EC2.ServiceResource.create_instances) command