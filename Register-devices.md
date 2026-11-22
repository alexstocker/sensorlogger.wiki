Please read the [API](https://github.com/alexstocker/sensorlogger/wiki/API) section for endpoint parameters and response formats.

## Register and send sample data

The [SensorLogger demo scripts](https://github.com/alexstocker/sensorlogger/tree/0.1-devel/scripts) replace the former manual cURL examples. They register a sample multi-data device, fetch its registered data types, and send simulated readings:

Run these commands from the SensorLogger app checkout. From the root of owncloud-docker-development, prefix each path with `sensorlogger/`.

```sh
php scripts/sensorlogger-demo.php register
php scripts/sensorlogger-demo.php types
php scripts/sensorlogger-demo.php extended
php scripts/sensorlogger-demo.php basic
```

Before running a command, configure `SENSORLOGGER_URL`, `SENSORLOGGER_USERNAME`, and `SENSORLOGGER_APP_PASSWORD`. Set the password to an ownCloud app password created in the account's Security settings. `types` and `extended` also need `SENSORLOGGER_DEVICE_ID`, which is generated and printed by `register`.

In the [owncloud-docker-development environment](https://github.com/alexstocker/owncloud-docker-development), these settings can be stored in its root `.env`. The script reads `SENSORLOGGER_*` settings from that file, and environment variables exported in the shell override the file values. See the [setup instructions](https://github.com/alexstocker/owncloud-docker-development#sensorlogger-api-demo-scripts). Outside that development environment, export the variables in your shell.

For sensors that only report temperature and humidity, `basic` can send logs without an explicit registration; the server creates the device automatically. For other sensor data, register the device first and use `extended`.

To continuously send demo readings, run:

```sh
scripts/sensorlogger-demo.sh basic 5
scripts/sensorlogger-demo.sh extended 5
```

Stop the loop with Ctrl-C. The PHP scripts require the cURL extension.

Next Step: [User Dashboard](https://github.com/alexstocker/sensorlogger/wiki/Users)
