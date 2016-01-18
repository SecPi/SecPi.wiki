The temperature sensor is able to detect if the temperature within a room is not within the configured range. This sensor class was implemented for the One Wire Digital Temperature DS18B20 sensor. For details about the wiring please check out https://www.samculley.co.uk/raspberry-pi-temperature-monitor/. In order for the sensor to work with your Raspberry Pi you have to edit the `/boot/config.txt` file and add `dtoverlay=w1-gpio` to it (reboot afterwards).

**Parameters for the Sensor:**
* device_id - Serial number/id under which the sensor will appear at /sys/bus/w1/devices/.
* min - Minimum temperature where the sensor doesn't trigger.
* max - Maximum temperature where the sensor doesn't trigger.
* bouncetime - Time where the sensor will not trigger again after it detected something.