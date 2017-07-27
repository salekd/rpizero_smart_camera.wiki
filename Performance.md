```
sudo pip install awscli
aws configure

aws s3 sync s3://rpizero-smart-camera-archive/human human
aws s3 sync s3://rpizero-smart-camera-archive/false_positive false_positive
```