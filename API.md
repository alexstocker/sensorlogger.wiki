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

## Demo scripts

The repository includes a command-line demo for registering a device, listing its data types, and sending simulated simple or extended readings:

- [sensorlogger-demo.php](https://github.com/alexstocker/sensorlogger/blob/0.1-devel/scripts/sensorlogger-demo.php)
- [sensorlogger-demo.sh](https://github.com/alexstocker/sensorlogger/blob/0.1-devel/scripts/sensorlogger-demo.sh) sends readings repeatedly at a configurable interval.

The PHP script supports the `register`, `types`, `basic`, and `extended` commands. It reads `SENSORLOGGER_URL`, `SENSORLOGGER_USERNAME`, `SENSORLOGGER_APP_PASSWORD`, and `SENSORLOGGER_DEVICE_ID` from the process environment. In the [owncloud-docker-development setup](https://github.com/alexstocker/owncloud-docker-development), it also reads these variables from the root `.env`; exported shell variables take precedence. Use an ownCloud app password, not the account password. See the [development setup instructions](https://github.com/alexstocker/owncloud-docker-development#sensorlogger-api-demo-scripts) for configuration details.

## createLog

### Simple

**Endpoint: /apps/sensorlogger/api/v1/createlog**

Add a SensorLog for a given deviceId

Params:

- deviceId (string), required
- date (string), optional server time used if not set
- humidity (float), optional
- temperature (float), optional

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
  "data":[]
}
```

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
## getDeviceDataTypes

**Endpoint: /apps/sensorlogger/api/v1/getdevicedatatypes**

Send a POST request with the device UUID:

```json
{
  "deviceId":"231d2508-786d-400d-bc35-0273a38f664d"
}
```

The successful response contains the device's registered data types in `data`:

```json
{
  "success": true,
  "message": "DataTypes for Device #231d2508-786d-400d-bc35-0273a38f664d",
  "data": [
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
}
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
