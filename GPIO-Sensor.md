The GPIO sensor is a sensor which detects a rising signal on a GPIO pin on the Raspberry Pi. Currently only the BCM format is implemented for GPIO pin numbering. To get more information about the pin layout please check:  
https://www.raspberrypi.org/documentation/usage/gpio/  
http://pinout.xyz/  

**Parameters for the Sensor:**
* gpio - Specifies the GPIO pin number (BCM format)  
* bouncetime - Time where the sensor will not trigger again after it detected something.

**Sample Config:**
```json
    "sensors": [
        {
            "id": 217,
            "module": "gpio_sensor",
            "class": "GPIOSensor",
            "params": {
                "gpio": "17",
                "bouncetime": "30000"
            }
        }
    ]
```