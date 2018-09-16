## 1) Download and extract 
SensorLogger to your owncloud apps/ directory or get it from the app store ([apps.owncloud.com](https://apps.owncloud.com/content/show.php/SensorLogger?content=174814)/[apps.nextcloud.com](https://apps.nextcloud.com/apps/sensorlogger))

## 2) Activate SensorLogger App

## 3) Create a [Device Password](https://doc.owncloud.org/server/latest/user_manual/session_management.html) 
for API calls

## 4) Testing

- Modify [sensorlogger/test/curl/post.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/post.php)
and set
  - $url //uri to your installation
  - $username //your username
  - $token //the [Device Password](https://doc.owncloud.org/server/latest/user_manual/session_management.html)  
  - deviceId (optional) you can leave this UUID as it is

- run post.php on command line like
  - php post.php

- login to your owncloud or nextcloud instance and have a look if you find a record in SensorLogger->List

If this works, you have now registered a device (humiditiy and temperature sensor data) and your first log entry. So, you can go ahead and use the more advanced...

## 5) [Register devices](https://github.com/alexstocker/sensorlogger/wiki/Register-devices#if-you-want-to-add-more-device-configuration-data-use-registerdevice-api-call)
and start submitting data for example by using [sensordata](https://github.com/alexstocker/sensordata)
Use this method to get a more complex sensor device (like VOCs ec.) with its data types registered.
