In order to access AWS Services from Raspberry Pi, the following steps are needed:
* Install python packages to upload images into Amazon S3.
* Configure the AWS credentials.



***
### Python software development kit

There are many software development kits (SDK) available for AWS: https://aws.amazon.com/tools/
I choose to use Python SDK.

https://boto3.readthedocs.io/en/latest/guide/quickstart.html

```
sudo apt-get install python-pip
sudo pip install boto3
```



***
### AWS Credentials

From the Identity and Access Management (IAM) Console, generate an access key (Access Keys -> Create New Access Key)

https://console.aws.amazon.com/iam/home#/security_credential

Download the AWS Command Line Interface (CLI)
https://aws.amazon.com/cli/

```
sudo apt-get install libyaml-dev libpython2.7-dev
sudo pip install awscli
```

Configure the AWS access using the command line interace
https://boto3.readthedocs.io/en/latest/guide/quickstart.html#configuration

Specify the access key and the secret access key. For region put eu-west-1 which corresponds to EU (Ireland)
http://docs.aws.amazon.com/general/latest/gr/rande.html

```
aws configure
```

Do the same for the root user.

```
sudo -i
aws configure
```