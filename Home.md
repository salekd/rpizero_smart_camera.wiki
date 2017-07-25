# Smart security camera with Raspberry Pi Zero and AWS

The instructions to install a security camera are given in the following steps:
1. Install Motion and get it running automatically on Raspberry Pi https://github.com/salekd/rpizero_smart_camera/wiki/Motion
2. Configure a palette of AWS Services described below https://github.com/salekd/rpizero_smart_camera/wiki/AWS-Services
   * Store images in **Amazon S3**.
   * Trigger an **Amazon Lambda** function when a new image is uploaded, taking care of the following steps.
   * Identify objects in the image using **Amazon Rekognition**.
   * Send e-mail notification using **Amazon Simple Email Service** if a human appears in the image.
3. Access AWS from Raspberry pi https://github.com/salekd/rpizero_smart_camera/wiki/AWS-on-Raspberry-Pi

![](https://github.com/salekd/rpizero_smart_camera/blob/master/camera.JPG)

I got the idea of improving a Raspberry Pi security camera with the Amazon Rekognition service from Mark West. Here are the original sources:
* https://github.com/markwest1972/smart-security-camera
* https://www.bouvet.no/bouvet-deler/utbrudd/building-a-motion-activated-security-camera-with-the-raspberry-pi-zero
* https://www.bouvet.no/bouvet-deler/utbrudd/smarten-up-your-pi-zero-web-camera-with-image-analysis-and-amazon-web-services-part-1