##createLog

###Simple

Endpoint: apps/sensorlogger/api/v1/createlog

```json
{
  "date":"2017-03-03 12:30:47",
  "humidity":34.700000762939,
  "deviceId":"f7645058-fe8c-11e6-bc64-92361f002671",
  "temperature":24
}
```

### Extended

Endpoint: apps/sensorlogger/api/v1/createlog

```json
{
  "date":"2017-03-03 12:30:47",
  "deviceId":"f7645058-fe8c-11e6-bc64-92361f002671",
  "data" : [
    {
      "dataTypeId": 1,
      "value": 37.012
    },
    {
      "dataTypeId": 2,
      "value": 9.225
    },
    {
      "dataTypeId": 2,
      "value": 3124
    }
  ]
}
``` 

##registerDevice

Endpoint: apps/sensorlogger/api/v1/registerdevice/

```json
{
  "deviceId":"231d2508-786d-400d-bc35-0273a38f664d",
  "deviceName":"Multi data sensor",
  "deviceType": "Indoor",
  "deviceGroup": "Wohnzimmer",
  "deviceParentGroup": "Wohnung Wien",
  "deviceDataTypes": [
    {
      "type": "temperature",
      "description": "Temperature",
      "unit": "°C"
    },
    {
      "type": "humidity",
      "description": "Humidity",
      "unit": "% r.F."
    },
    {
      "type": "co2",
      "description": "Carbon dioxide",
      "unit": "ppm"
    }
  ]
}
```

##getDeviceDataTypes

Endpoint: apps/sensorlogger/api/v1/getdevicedatatypes/

```json
{
  "deviceId":"231d2508-786d-400d-bc35-0273a38f664d"
}
```