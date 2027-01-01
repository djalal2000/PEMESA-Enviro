# PEMESA-Enviro

PEMESA-Enviro collects environmental measurements and Bluetooth Low Energy (BLE) beacon signals in healthcare settings. Room identifiers provide context for the activities recorded with [PEMESA-Wearable](https://github.com/djalal2000/PEMESA-Wearable).

## Data collection

Raspberry Pi stations publish readings to an MQTT broker. A Python proxy writes them to the `environment` bucket in InfluxDB.

- **Environmental sensors** measure temperature, humidity, atmospheric pressure, light, noise and air quality, depending on the hardware.
- **BLE scanners** record signal strength (RSSI) from known beacons to estimate room-level proximity.

## Quick start

Run the commands below from the repository root on the indicated device.

1. **Configure the deployment.** Set the MQTT broker and InfluxDB connection details in your local copy of `src/servers.py`. Register the beacons in `src/beacons_config.py`. Keep credentials out of Git.
2. **On the proxy host**, ensure the `environment` bucket exists, then run these commands.

   ```bash
   python3 -m pip install -r src/mqttProxy/requirements.txt
   python3 src/mqttProxy/main.py
   ```

3. **On each Enviro+ station**, follow the [hardware setup guide](src/enviroplus/README.md), activate the sensor environment and assign a unique room identifier.

   ```bash
   source ~/.virtualenvs/pimoroni/bin/activate
   python3 -m pip install 'aiomqtt>=2,<3' bleak
   ROOM_ID=room_01 python3 src/enviroplus/main.py
   ```

   If `ROOM_ID` is omitted, the station uses its hostname.

**Other station setups**  
 [Adafruit](src/adafruit/) · [GrovePi](src/grovepi/) · [Pimoroni](src/pimoroni/) · [BLE only](src/proximity/).
