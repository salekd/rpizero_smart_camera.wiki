

http://htmlpreview.github.io/?https://github.com/Motion-Project/motion/blob/master/motion_guide.html
https://github.com/Motion-Project/motion/releases

```
wget https://github.com/Motion-Project/motion/releases/download/release-4.0.1/pi_jessie_motion_4.0.1-1_armhf.deb
sudo apt-get install gdebi-core
sudo gdebi pi_jessie_motion_4.0.1-1_armhf.deb
```

```
mkdir .motion
cp /etc/motion/motion.conf .motion/
```

```
motion -c .motion/motion.conf
```

http://192.168.2.15:8081/

rc.local, cron job to delete pictures regularly