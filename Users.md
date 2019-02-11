This document you can find usefull information about SensorLogger frontend. If you want to know on how you can add sensor devices read [Configuration](https://github.com/alexstocker/sensorlogger/wiki/Configuration) and [API](https://github.com/alexstocker/sensorlogger/wiki/API) sections.

## Dashboad

### Widgets
* Available Widgets
   - Data List - Lists the latest 10 records 
   - Chart - Draw static line chart of sensor data
   - Current Data - Shows the last record
   - Live-Current Data - Lists almost real-time sensor data
   - Live-Chart - Draws almost a real-time chart
   - 24h Max Values - Lists the maximum values of the last 24 hours @deprecated

* Requirement
   - [Device](#devices) has to be available
   
* Features
   * Create Widget
   * Delete Widget

#### Create Widget
![Add SensorLogger Widget to Dashboard](https://github.com/alexstocker/sensorlogger/wiki/images/add_widget.png)

## List

## Devices

### Create Device
In order to make use of SensorLogger you need to have access to the Device you want to log data from.

Hardware you may use and SensorData you may log
* Raspberry PI
   * [HowTo log climate data](https://www.html5live.at/2017/03/raspberry-pi-climate-data-logger-using-adafruit-and-a-dht22/)
* your local computer
   * Fan speed
   * CPU Temperature
   * ...
* remote server you manage
   * Server load
   * Memory usage
   * Disk space
   * ...
* your smartphone
   * Acceleration
   * Gyration
   * Battery charge
   * GPS data
   * ...
* Arduino
  * [NodeMCU Example and Python Example](https://github.com/alexstocker/sensordata)

... whatever you can imagine and makes sense to you.

There a two different ways to create a Device

1. Simple
2. Complex (aka Extended)

Simple Devices are [created on-the-fly](https://github.com/alexstocker/sensorlogger/wiki/API#simple) while pushing log data to SensorLogger. 
More [complex Devices need to be registered](https://github.com/alexstocker/sensorlogger/wiki/API#registerdevice) in order to get different data types assigned.
After the device has been registered you, you need to set the right dataTypeIds to to your [Extended createLog](https://github.com/alexstocker/sensorlogger/wiki/API#extended) request.

If you have any questions. Please feel free to [create an usage issue](https://github.com/alexstocker/sensorlogger/issues/new?assignees=&labels=question&template=question-template.md&title=%5BUSAGE%5D).

### Edit Device
* Edit Device Name
* Create Device Group
* Create Parent Device Group
* Create Device Type
* WipeOut Device (Delete entire Device, related Logs and DataTypes) ![WipeOut Device](https://github.com/alexstocker/sensorlogger/blob/master/img/icon-erase.svg)

![Create Device Group](https://github.com/alexstocker/sensorlogger/wiki/images/create_device-group.png)

> Prior to Release 0.1.0 click on the table row to open Sidebar 


## Device Types

## Device Groups

## Data Types

## Shared with you

## Shared with others

## Shared by Link



