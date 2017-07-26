### Installing TensorFlow on Raspberry Pi

TensorFlow is available for Raspberry Pi 3 Model B in the repository below.

https://github.com/samjabrahams/tensorflow-on-raspberry-pi/

The instructions below work on Raspberry Pi 3 Model B but unfortunately not on Raspberry Pi Zero W.
The reason apparently is that TensorFlow has specific build information which has instructions unavailable on ARMv6Z (see the discussion here https://github.com/samjabrahams/tensorflow-on-raspberry-pi/issues/43).

```
sudo apt-get update
sudo apt-get install python-pip python-dev

wget https://github.com/samjabrahams/tensorflow-on-raspberry-pi/releases/download/v1.1.0/tensorflow-1.1.0-cp27-none-linux_armv7l.whl
sudo pip install tensorflow-1.1.0-cp27-none-linux_armv7l.whl

sudo pip uninstall mock
sudo pip install mock
```

Since we cannot run TensorFlow on Raspberry Pi Zero W directly, let us use the TensorFlow Object Detection API in the cloud.



***
### TensorFlow Object Detection API

From a Linux machine, start a new virtual environment.

```
virtualenv rpizero_smart_camera_env
source rpizero_smart_camera_env/bin/activate
```

Install the following packages.

```
pip install tensorflow
pip install Pillow
```

Download TensorFlow Object Detection API. Clone the TensorFlow Models repository

```
git clone https://github.com/tensorflow/models.git
```

and copy the `object_detection` folder to your `rpizero_smart_camera` folder.

This page lists the available pre-trained models for the object detection:
https://github.com/tensorflow/models/blob/master/object_detection/g3doc/detection_model_zoo.md
The models are trained on the COCO dataset http://mscoco.org/
Download the ssd_mobilenet_v1_coco model:

```
wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz
```

You should be able to successfully test the object detection locally.

```
python object_detection_test.py
```



***
### Deployment package for Amazon Lambda

Copy all non-standard packages into a new folder called `vendored`.

```
mkdir vendored
cp -r rpizero_smart_camera_env/lib/python2.7/site-packages/* vendored
```

Add the `object_detection` package there.

```
cp -r object_detection rpizero_smart_camera_env/lib/python2.7/site-packages/ vendored
```

Since the deployment package cannot exceed 250MB we will have to remove some unnecessary stuff.

```
rm -r vendored/object_detection/test_images/
rm -r vendored/object_detection/g3doc/
rm -r vendored/tensorflow/tensorboard
```

Create a .zip file with the lambda function and the directory containing all dependencies.

```
zip -r deployment_package.zip vendored object_detection_lambda.py --exclude \*.pyc
```

From the AWS Lambda console https://eu-west-1.console.aws.amazon.com/lambda/home
Create new lambda function called rpizero-smart-camera-tf with the following settings:
* For Code entry type choose Upload a .ZIP file.
* Handler: object_detection_lambda.lambda_handler
* Role: Choose an existing role
* Existing role: service-role/rpizero-smart-camera-role
* Add trigger for new objects appearing in the rpizero-smart-camera-upload S3 bucket. 


