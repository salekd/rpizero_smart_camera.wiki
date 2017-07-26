On a quiet day, I see around 200 events detected in front of my front door by the Motion software per day.

Pricing of AWS Services is approximately the following:
* Amazon Lambda for 1M requests: $0.20
* Amazon Lambda for 1Ms runtime with 128MB memory: $2.08
* Amazon Lambda for 1Ms runtime with 512MB memory: $8.34
* Amazon Rekognition for 1000 images: $1.00
* Amazon S3 for 1GB per month: $0.02
* Amazon SES: negligible

Initial remarks:
* The price for executing a Lambda function, give the total number of requests per month, is negligible.
* Given the size of an image is around 100kB, the total size of 200*30 images per month is around 600MB. Therefore, the price for the S3 storage is negligible.

***
### Costs of Amazon Lambda with AWS Rekognition

The lambda function with AWS Rekognition requires 128MB memory and runs for around 3s.
* With 200*30 images per month this leads to around 18ks, i.e. $0.04.
On top of this, we need to pay $6.00 for AWS Rekognition.
* Assuming up to 1000 events detected by the Motion software on a busy day, this may rise to $30.00 per month!

***
### Costs of Amazon Lambda with TensorFlow Object Detection API

The lambda function with TensorFlow Object Detection API requires 512MB memory and runs for around 30s.
* With 200*30 images per month this leads to around 180ks, i.e. $1.54.
* Assuming up to 1000 events detected by the Motion software on a busy day, this may rise to around $7.50 per month.

Since there are no costs associated with the image classification by TensorFlow Object Detection API, this makes it an affordable option.