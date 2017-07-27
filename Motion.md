**Motion** is a program that monitors the video signal from one or more cameras and is able to detect if a significant part of the picture has changed.
* repository: https://github.com/Motion-Project/motion
* documentation: http://htmlpreview.github.io/?https://github.com/Motion-Project/motion/blob/master/motion_guide.html
* strategy for the motion detection: https://github.com/Motion-Project/motion/wiki/Technology



***
### Install Motion

Get the software package from https://github.com/Motion-Project/motion/releases

```
wget https://github.com/Motion-Project/motion/releases/download/release-4.0.1/pi_jessie_motion_4.0.1-1_armhf.deb
sudo apt-get install gdebi-core
sudo gdebi pi_jessie_motion_4.0.1-1_armhf.deb
```



***
### Configuration

Copy the configuration file

```
mkdir .motion
cp /etc/motion/motion.conf .motion/
```

and make the following changes (the modified configuration file can be found in this repository):
* Uncomment the mmalcam_name vc.ril.camera parameter.
* Uncomment target_dir and change its associated value to ’/home/pi/motion’
* Ensure that ffmpeg_output_movies is set to 'off'
* Set stream_localhost to ‘off’
* Set webcontrol_localhost to 'off’
* Set quality to '100'
* Set locate_motion_mode to ‘preview’ in case you want to identify where the motion is. This may confuse the object detection algorithm.
* Set locate_motion_style to ‘box’ in case you want to identify where the motion is.
* Set event_gap to '10'
* Set output_pictures to 'center'
* Set text_changes to 'on'
* A command can be executed when a new image is saved. This can be used to upload images to Amazon S3 by setting on_picture_save to '/home/pi/rpizero_smart_camera/upload_file.py'

I keep the default image resolution of 320x200 pixels.



***
### Run

Run Motion with your configuration file.

```
motion -c /home/pi/.motion/motion.conf
```

Video stream is available on port 8081, e.g. http://192.168.2.15:8081/

Configurations can be changed on the fly using the web control on port 8080.

Images with the motion detected will be saved in the `/home/pi/motion` directory.



***
### Start when Raspberry Pi boots

In order to run Motion automatically after the Raspberry Pi starts add the following line into `/etc/rc.local` and reboot.

```
motion -c /home/pi/.motion/motion.conf &
```

The log messages can be monitored like this.

```
tail -f /var/log/syslog
```

Type `ps aux | grep motion` to find the process id. The process can be terminated by `sudo kill -0`.