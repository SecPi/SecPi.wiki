The temperature sensor is able to detect if the temperature within a room is not in the configured range. This sensor class was implemented for the One Wire Digital Temperature DS18B20 sensor. For details about the wiring and basic setup please check out https://www.samculley.co.uk/raspberry-pi-temperature-monitor/. In order for the sensor to work you have to edit the `/boot/config.txt` file and add `dtoverlay=w1-gpio` to it.

**Parameters for the Sensor:**

