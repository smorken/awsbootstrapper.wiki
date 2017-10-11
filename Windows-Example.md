# Windows Example

Example files are included in this repository under /WindowsExample

In this example a batch file is uploaded to S3, a single instance is created, it is issued commands to pull code from this repository, run the batch file, then terminate itself.

## Steps to run

In order to run this example you need to take the following steps:
1. Create an S3 bucket, and an IAM role which allows read and write access to the bucket
1. Create an instance with the IAM role from step 1. Install git, and python with boto3.  Save it as an Amazon Machine Image (AMI). 
1. Modify the instanceConfig.json file in the /WindowsExample directory.  Set your preferred region on line 3, and your AMI from step 2 on line 5.  
1. Modify the manifest.json file in the /WindowsExample directory. Specfiy the bucket name from step 1.
1. [Set up](https://github.com/smorken/awsbootstrapper/wiki#setup) local AWS permissions
1. Run uploader.py. The command can be seen in the uploadToS3.bat file. This will upload the contents of ./input to the S3 bucket
1. Run launcher.py. The command can be seen in the launch.bat file. this will create an instance which will download the input and run the commands
1. After the instance terminates itself, run downloader.py. The command can be seen in the downloadFromS3.bat file. this will download the output created by the instance