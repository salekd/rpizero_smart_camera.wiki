### Viewing images

Since Amazon S3 does not support viewing images in a browser, it is convenient to download the images to disk. This can by done either by using `aws s3 cp` or by using `aws s3 sync` which only downloads newer files when executed repeatedly.
 
```
sudo pip install awscli
aws configure

aws s3 sync s3://rpizero-smart-camera-archive/human human
aws s3 sync s3://rpizero-smart-camera-archive/false_positive false_positive
```



***
### Amazon Rekognition

![](https://github.com/salekd/rpizero_smart_camera/blob/master/20170725072151-00.jpg)

A human is identified with 99% probability in this picture.

![](https://github.com/salekd/rpizero_smart_camera/blob/master/20170725072126-00.jpg)

However, the algorithm identifies me as a dog with 53% probability when walking away from the camera
([great dane](https://en.wikipedia.org/wiki/Great_Dane) to be more precise).



***
### TensorFlow Object Detection API

![](https://github.com/salekd/rpizero_smart_camera/blob/master/20170727182728-00.jpg)

This is an example of how the detection with TensorFlow Object Detection API looks like. A person is identified with 97% probability.