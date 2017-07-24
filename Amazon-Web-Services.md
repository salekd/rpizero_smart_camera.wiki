https://eu-west-1.console.aws.amazon.com/rekognition/home

https://www.bouvet.no/bouvet-deler/utbrudd/smarten-up-your-pi-zero-web-camera-with-image-analysis-and-amazon-web-services-part-2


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



***
### S3 buckets

Create S3 buckets called `rpizero-smart-camera-upload` and `rpizero-smart-camera-archive` from
https://s3.console.aws.amazon.com/s3/home

In the `rpizero-smart-camera-upload`, create directories `human` and `false_positive`.



***
### Amazon Simple Email Service

Add your e-mail address Amazon Simple Email Service (SES) by clicking on Verify New Email Address in
https://eu-west-1.console.aws.amazon.com/ses/home?region=eu-west-1#verified-senders-email

You will receive a confirmation e-mail in your inbox to verify the address.



*** 
### Identity and Access Management

Create new role (I call it rpizero-smart-camera-role) in Identity and Access Management (IAM) 
https://console.aws.amazon.com/iam/home

Make sure the following managed policies are attached to this role:
* AmazonS3FullAccess
* AmazonSESFullAccess
* AmazonRekognitionReadOnlyAccess



***
### Lambda function



