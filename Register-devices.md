Please read [API](https://github.com/alexstocker/sensorlogger/wiki/API) Section too.

### To register a default device simply perform a createLog request
A default device provides temperature and humidity only. Such as DHT22(AM2302) or DHT11 sensors.

```php
	$url = 'http://YOUR-OWNCLOUD-INSTANCE/index.php/apps/sensorlogger/api/v1/createlog/';

	$humidity = mt_rand (1.00*10, 99.99*10) / 10;
	$temperature = mt_rand (-9.00*10, 49.99*10) / 10;

	$array = array("deviceId" => "f7645058-fe8c-11e6-bc64-92361f002671",
					"temperature" => $temperature,
					"humidity" => $humidity,
					"date" => date('Y-m-d H:i:s'));
	$data_json = json_encode($array);

	$username = 'YOUR-USERNAME';
	$token = 'YOUR-DEVICE-PASSWORD';

	$ch = curl_init();
	curl_setopt($ch, CURLOPT_URL, $url);
	curl_setopt($ch, CURLOPT_HTTPHEADER, array('Content-Type: application/json'));
	curl_setopt($ch, CURLOPT_USERPWD, $username . ":" . $token);
	curl_setopt($ch, CURLOPT_POST, 1);
	curl_setopt($ch, CURLOPT_POSTFIELDS,$data_json);
	curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
	$response  = curl_exec($ch);
	curl_close($ch);
```


### If you want to add more device configuration data use registerDevice API call

```php

$url = 'http://YOUR-OWNCLOUD-INSTANCE/index.php/apps/sensorlogger/api/v1/registerdevice/';
	
	$data_json = "{
	  \"_route\":\"sensorlogger.apisensorlogger.registerDevice\",
	  \"deviceId\":\"231d2508-786d-400d-bc35-0273a38f664d\",
	  \"deviceName\":\"Multi data sensor\",
	  \"deviceType\": \"Indoor\",
	  \"deviceGroup\": \"Wohnzimmer\",
	  \"deviceParentGroup\": \"Wohnung\",
	  \"deviceDataTypes\": [
		{
		  \"type\": \"temperature\",
		  \"description\": \"Temperature\",
		  \"unit\": \"°C\"
		},
		{
		  \"type\": \"humidity\",
		  \"description\": \"Humidity\",
		  \"unit\": \"% r.F.\"
		},
		{
		  \"type\": \"co2\",
		  \"description\": \"Carbon dioxide\",
		  \"unit\": \"ppm\"
		}
	  ]
	}";
	
	$username = 'YOUR-USERNAME';
	$token = 'YOUR-DEVICE-PASSWORD';
	
	$ch = curl_init();
	curl_setopt($ch, CURLOPT_URL, $url);
	curl_setopt($ch, CURLOPT_HTTPHEADER, array('Content-Type: application/json'));
	curl_setopt($ch, CURLOPT_USERPWD, $username . ":" . $token);
	curl_setopt($ch, CURLOPT_POST, 1);
	curl_setopt($ch, CURLOPT_POSTFIELDS,$data_json);
	curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
	$response  = curl_exec($ch);
	curl_close($ch);

```
Next Step [User Dashboard](https://github.com/alexstocker/sensorlogger/wiki/Users)
