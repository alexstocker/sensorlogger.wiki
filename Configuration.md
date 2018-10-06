## Dashboard

### Configuration Options
- Widgets
   - Data List
   - Chart
   - Current Data
   - Live-Current Data
   - Live-Chart

Requirement
- [Device](#devices) has to be available

## List

## Devices

To make a device available you have to **register** it

### Easy
To **easy** register a device you just have to do a **simple** API **createLog** call
- [simple](https://github.com/alexstocker/sensorlogger/wiki/API-Calls#simple)
This will create/register a device automatically

advantages:
- no need to do anything else

disadvantage:
- only two data columns (temperature and humidity) available

### Advanced
If you have a more complexe device which provides different data like VOCs (air quality sensors) you want to make use of **RegisterDevice** API
- [advanced](https://github.com/alexstocker/sensorlogger/wiki/API-Calls#registerdevice)

advantage:
- use almost any device
- use almost any data
- custom device types
- custom data types
- custom data units
- custom device groups
- custom device parent groups

disadvantage:
- not so simple

### Configuration Options
- Title
- Group
- Parent Group
- Device Type

## Device Types

> no configuration options

## Device Groups

> no configuration options

## Data Types

> no configuration options