The Buzzer action can be used to make a beeping sound with a piezo buzzer. The buzzer is connected to a GPIO pin and to Ground.  

Class: Buzzer  
Module: buzzer  

**Parameters:**
* gpio_pin - Specifies the GPIO pin number (BCM format)
* duration - Duration time of making noise (in seconds)

**Sample Config:**
```json
"actions": [
        {
            "id": 14,
            "module": "buzzer",
            "class": "Buzzer",
            "params": {
            	"duration": "30",
            	"gpio_pin": "17"
            }
        }
    ]
```