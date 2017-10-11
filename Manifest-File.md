The manifest is a json format file that describes the instance commands and required documents.  The manifest contains project name, bucket name, and list of documents required for the application.
Each document represents either a directory or a file on instances or on a local path.  For storage on S3 each document is stored as a compressed (zipped) file whether it is a single file or a directory containing multiple files.
fields:

# ProjectName
The name of the project, this is used to tag EC2 Instances, and also as the root key for S3 storage

# BucketName
The name of the S3 bucket to store files

# Documents
Consists of document descriptions with names, local storage path, instance storage path, and direction

**Name**

Each document has a unique name, and this name is used as a key in S3 storage.  If the name contains the '/' this is legal and the key will be nested within S3 as expected

**Direction**

The direction field is one of LocalToAWS, AWSToLocal or Static

* LocalToAWS The AWSBootstrapper uploader.py utility will upload this directory or file to a compressed file on S3 storage.  Instances will automatically download this document to the specified AWSInstancePath on start up. (example: input files)
* AWSToLocal Instances will publish this document to S3 at the end of the instance run (example: simulation output) 
* Static AWSBootstrapper will download this file on instance startup.  The S3 data associated with this document is not modifiable by AWSBootstrapper (example: large datafiles that reside on S3 permanently)

**AWSInstancePath** 

This is the path where the document is stored on an AWS instance

**LocalPath**

This is the path where the document is stored locally

# InstanceJobs
The InstanceJobs section enumerates the AWS instances to use for the application.  Each entry consists of the following fields:

**Id**

Id is a unique numeric id for the instance

**RequiredS3Data**

The names of the documents required for the instance, refers to the S3 section of the manifest file.  Depending on the “Direction” field of the referenced document, the instance will either download the file from S3 or upload it to S3 before the instance shuts down.

**Commands**

contains the list of instance specific sequential commands to issue to the instance via the python subprocess method

# Example
    {
        "S3": {
            "ProjectName": "AWSBootstrapperWindowsExample", 
            "BucketName": "my_bucket", 
            "Documents": [
                {
                    "Direction": "LocalToAWS", 
                    "AWSInstancePath": "C:\\work\\input", 
                    "Name": "input", 
                    "LocalPath": ".\\input"
                }, 
                {
                    "Direction": "AWSToLocal", 
                    "AWSInstancePath": "C:\\work\\output", 
                    "Name": "output", 
                    "LocalPath": ".\\output"
                }
            ]
        }, 
        "InstanceJobs": [
            {
                "Id": 1,
                "Commands": [
                    {
                        "Args": [ "hello world", "c:\\work\\output\\helloworld.txt" ], 
                        "Command": "c:\\work\\input\\instanceJob.bat"
                    }
                ], 
                "RequiredS3Data": [
                    "input",
                    "output"
                ]
           }
        ]
    }