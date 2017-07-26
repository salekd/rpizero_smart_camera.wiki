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



```
virtualenv rpizero_smart_camera_env
source rpizero_smart_camera_env/bin/activate
```

```
#pip install opencv-python
pip install tensorflow
pip install Pillow
```

Download the model

```
wget http://download.tensorflow.org/models/object_detection/ssd_mobilenet_v1_coco_11_06_2017.tar.gz
tar -zxvf ssd_mobilenet_v1_coco_11_06_2017.tar.gz
```

```
python object_detection_test.py
```

```
cp -r object_detection rpizero_smart_camera_env/lib/python2.7/site-packages/
```

```
rm -r vendored/object_detection/test_images/
rm -r vendored/object_detection/g3doc/
rm -r vendored/tensorflow/tensorboard
```

```
#cd rpizero_smart_camera_env/lib/python2.7/site-packages/
#zip -r ~/rpizero_smart_camera_env.zip . --exclude \*.pyc

cp -r rpizero_smart_camera_env/lib/python2.7/site-packages/* vendored/
zip -r deployment_package.zip vendored object_detection_lambda.py --exclude \*.pyc
```

Upload the zip file to S3.
Create new lambda function rpizero-smart-camera-tf
For Code entry type choose Upload a file from Amazon S3

Handler*
object_detection_lambda.lambda_handler


Role*
Choose an existing role
Existing role*
service-role/rpizero-smart-camera-role



