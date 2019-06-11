- [createLog](#createlog)
  * [Simple](#simple)
    + [Example Request](#example-request)
    + [Example Success Response](#example-success-response)
  * [Extended](#extended)
    + [Example Request](#example-request-1)
    + [Example Success Response](#example-success-response-1)
- [registerDevice](#registerdevice)
  * [Example Request](#example-request-2)
  * [Example Success Response](#example-success-response-2)
- [getDeviceDataTypes](#getdevicedatatypes)
  * [Response](#response)
- [Errors](#errors)
  * [Codes](#codes)
  * [Example](#example)

## createLog

### Simple

**Endpoint: /apps/sensorlogger/api/v1/createlog**

Add a SensorLog for a given deviceId

Params:

- deviceId (string), required
- date (string), optional server time used if not set
- humidity (float), optional
- temperatur (float), optional

> If given "deviceId" does not exists, a new device with this id will be created automatically.


#### Example Request
```json
{
  "date":"2017-03-03 12:30:47",
  "deviceId":"f7645058-fe8c-11e6-bc64-92361f002671",
  "humidity":34.700000762939,
  "temperature":24
}
```
#### Example Success Response
```json
{
  "success":true,
  "message":"Sensor Log successfully stored",
  "data":null
}
```

Example: [post.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/post.php)

### Extended

**Endpoint: /apps/sensorlogger/api/v1/createlog**

> To be able to store an extended log successfully [registration](#registerdevice) of the device is **required**

#### Example Request
```json
{
  "date":"2017-03-03 12:30:47",
  "deviceId":"f7645058-fe8c-11e6-bc64-92361f002671",
  "data" : [
    {
      "dataTypeId": 1,
      "value": -0.3
    },
    {
      "dataTypeId": 2,
      "value": 19
    },
    {
      "dataTypeId": 3,
      "value": 795.9
    }
  ]
}
``` 
#### Example Success Response
```json
{
  "success":true,
  "message": "Sensor Log successfully stored",
  "data": [
    {
      "dataTypeId":1,
      "value":-0.3
    },
    {
      "dataTypeId":2,
      "value":19
    },
    {
      "dataTypeId":3,
      "value":795.9
    }
  ]
}
```

* Examples: 
   * [post_extended.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/post_extend.php)
   * [post_extended_0.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/post_extend_0.php) 

## registerDevice

**Endpoint: /apps/sensorlogger/api/v1/registerdevice**

Params:
* deviceId(string), **required**
* deviceName(string), optional
* deviceType(string), optional
* deviceGroup(string), optional
* deviceParentGroup(string), optional
* deviceDataTypes(array), **required**
  * type(string), required
  * description(string), required
  * unit(string), required

### Example Request 
```json
{
  "deviceId":"231d2508-786d-400d-bc35-0273a38f664d",
  "deviceName":"Multi data sensor",
  "deviceType": "Indoor",
  "deviceGroup": "Wohnzimmer",
  "deviceParentGroup": "Wohnung",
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

### Example Success Response
```json
{
  "success":true,
  "message":"Device successfully registered",
  "data": [
    {
      "id":"1",
      "description":"Temperatur",
      "type":"temperature",
      "short":"\u00b0C"
    },
    {
      "id":"2",
      "description":"Luftfeuchtigkeit",
      "type":"humidity",
      "short":"% r.F."
    },
    {
      "id":"3",
      "description":"Carbon dioxide",
      "type":"CO2","short":"ppm"
    }
  ]
}
```
Example: 
- [register.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/register.php) 
- [register_extend_0.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/register_extend_0.php)

## getDeviceDataTypes

**Endpoint: /apps/sensorlogger/api/v1/getdevicedatatypes**

```json
{
  "deviceId":"231d2508-786d-400d-bc35-0273a38f664d"
}
```

Example: [getdatatypes.php](https://github.com/alexstocker/sensorlogger/blob/master/tests/curl/getdatatypes.php) 

### Response

```json
[
  {
    "id":"4",
    "description":"Carbon monoxide",
    "type":"CO",
    "short":"ppm"
  },{
    "id":"5",
    "description":"Ethanol",
    "type":"C2H6OH",
    "short":"ppm"
  },{
    "id":"6",
    "description":"Hydrogen",
    "type":"H2",
    "short":"ppm"
  },{
    "id":"7",
    "description":"Ammonia",
    "type":
    "NH3","short":"ppm"
  },{
    "id":"8",
    "description":"Methane",
    "type":"CH4",
    "short":"ppm"}
]
```

## Errors

### Codes

* 9001 ... missing params
* 9002 ... device already exists
* 9404 ... not found
* 9405 ... not allowed
* 9999 ... unknown problem

```json
{
  "success":false,
  "error": { 
    "code":9999,
    "message":"Some Error message"
  }
}
```

### Example
```json
{
  "success":false,
  "error": {
    "code":9404,
    "message":"Device #000e643ee8-0f9f-11e7-93ae-92361f002675 not registered"
  }
}
```
