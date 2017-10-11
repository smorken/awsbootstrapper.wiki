The instance config file is a json format config file that describes the AWS instance creation config, and the commands to run at the start up of all instances.

# EC2Config Section
This information is passed directly to the boto3 resource.create_instances function. See that [documentation](http://boto3.readthedocs.io/en/latest/reference/services/ec2.html#EC2.ServiceResource.create_instances) for options

# BootStrapperConfig Section
Contains the commands to run for all instances upon start up.

# Example
    {
      "EC2Config": {
        "Region": "ca-central-1",
        "InstanceConfig": {
          "ImageId": "ami-xxxxxxxx",
          "InstanceType": "t2.micro",
          "IamInstanceProfile": {
            "Name": "fullAccessToS3"
          },
          "InstanceInitiatedShutdownBehavior": "terminate"
        }
      },
      "BootStrapperConfig": {
        "WorkingDirectory": "c:\\work",
        "PythonPath": "c:\\python27\\python.exe",
        "BootStrapScriptPath": "c:\\work\\AWSBootStrapper\\awsinstancebootstrapper.py",
        "LineBreak": "\n",
        "BootstrapCommands": [
          "<script>",
          "mkdir c:\\work\\output",
          "git.exe clone --recursive -v https://github.com/smorken/awsbootstrapper.git c:\\work\\AWSBootStrapper",
          "$BootStrapScript",
          "shutdown /s",
          "</script>"
        ]
      }
    }

In the example any instances launched will be launched with the specified EC2Config, an instance specific $BootStrapScript command will be issued, and when that's done, the instance will shut down and delete itself.