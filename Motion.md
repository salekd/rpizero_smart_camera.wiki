Motion is a program that monitors the video signal from one or more cameras and is able to detect if a significant part of the picture has changed.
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

and make the following changes:
* Uncomment the mmalcam_name vc.ril.camera parameter.
* Uncomment target_dir and change it's associated value to ’/home/pi/motion’
* Ensure that ffmpeg_output_movies is set to 'off'
* Set stream_localhost to ‘off’
* Set webcontrol_localhost to 'off’
* Set locate_motion_mode to ‘preview’
* Set locate_motion_style to ‘box’
* Set event_gap to '10'
* Set output_pictures to 'center'
* Set text_changes to 'on'



***
### Run

Run Motion with your configuration file.

```
motion -c .motion/motion.conf
```

Video stream is available on port 8081, e.g. http://192.168.2.15:8081/

Configurations can be changed on the fly using the web control on port 8080.