This wiki describes how to configure AWS Services such that:
* An **Amazon Lambda** function is called upon upload of a new image into **Amazon S3**.
* This lambda function uses **Amazon Rekognition** to recognise humans in the image https://aws.amazon.com/rekognition
* If a human is recognised, an e-mail notification is sent using **Amazon Simple Email Service**.

These instructions are a simplified version of the original work by Mark West: https://www.bouvet.no/bouvet-deler/utbrudd/smarten-up-your-pi-zero-web-camera-with-image-analysis-and-amazon-web-services-part-2



***
### S3 buckets

Create S3 buckets called `rpizero-smart-camera-upload` and `rpizero-smart-camera-archive` in
https://s3.console.aws.amazon.com/s3/home

In the `rpizero-smart-camera-archive` bucket, create directories `human` and `false_positive`.

These directories can be synced with directories on your local machine using the commands below. This will be useful later on when viewing or saving images from the security camera.

```
aws s3 sync s3://rpizero-smart-camera-archive/human human
aws s3 sync s3://rpizero-smart-camera-archive/false_positive false_positive
```



***
### Amazon Simple Email Service

Add your e-mail address Amazon Simple Email Service (SES) by clicking on Verify New Email Address in
https://eu-west-1.console.aws.amazon.com/ses/home?region=eu-west-1#verified-senders-email

You will receive a confirmation e-mail in your inbox to verify the address.



*** 
### Role

Create new role (I call it rpizero-smart-camera-role) in Identity and Access Management (IAM) 
https://console.aws.amazon.com/iam/home

Make sure the following managed policies are attached to this role:
* AmazonS3FullAccess
* AmazonSESFullAccess
* AmazonRekognitionReadOnlyAccess



***
### Lambda function

Create a lambda function in
https://eu-west-1.console.aws.amazon.com/lambda/home

My function is called rpizero-smart-camera-rekognition and it is defined in the following way:
* Code can be found here: https://github.com/salekd/rpizero_smart_camera/blob/master/rekognition-python.py
* Role: Choose an existing role
* Existing role: service-role/rpizero-smart-camera-role
* Make sure to define a trigger for the lambda function such that it gets called after a new image is uploaded into S3. Add new trigger with the following settings:
   * Trigger type: S3
   * Bucket: `rpizero-smart-camera-upload`
   * Event Type: Object Created (All)
   * Suffix: jpg
* 128MB memory and 10s timeout.
* Under Actions, you can Configure test event. From Sample event template choose S3 Put and make sure the following is set correctly:
   * Bucket name is `rpizero-smart-camera-upload`
   * Object key corresponds to a file that exists in the S3 bucket.