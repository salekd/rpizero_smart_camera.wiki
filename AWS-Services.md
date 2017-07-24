
https://eu-west-1.console.aws.amazon.com/rekognition/home

https://www.bouvet.no/bouvet-deler/utbrudd/smarten-up-your-pi-zero-web-camera-with-image-analysis-and-amazon-web-services-part-2



***
### S3 buckets

Create S3 buckets called `rpizero-smart-camera-upload` and `rpizero-smart-camera-archive` in
https://s3.console.aws.amazon.com/s3/home

In the `rpizero-smart-camera-upload`, create directories `human` and `false_positive`.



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
* Code can be found here:
* Under Actions, you can Configure test event. I use the following configuration:
* Make sure to define a trigger for the lambda function such that it gets called after a new image is uploaded into S3. Add new trigger with the following settings:
   * Trigger type: S3
   * Bucket: rpizero-smart-camera-upload
   * Event Type: Object Created (All)
   * Suffix: jpg