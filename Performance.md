### Viewing images

Since Amazon S3 does not support viewing images in a browser, it is convenient to download the images to disk. This can by done either by using `aws s3 cp --recursive` or by using `aws s3 sync` which only downloads newer files when executed repeatedly.
 
```
sudo pip install awscli
aws configure

aws s3 sync s3://rpizero-smart-camera-archive/human human
aws s3 sync s3://rpizero-smart-camera-archive/false_positive false_positive
```



***
### Amazon Rekognition



***
### TensorFlow Object Detection API
