The instance config file is a json format config file that describes the AWS instance creation config, and the commands to run at the start up of all instances.

# EC2Config 
This information is passed directly to the boto3 resource.create_instances function. See that [documentation](http://boto3.readthedocs.io/en/latest/reference/services/ec2.html#EC2.ServiceResource.create_instances) for options