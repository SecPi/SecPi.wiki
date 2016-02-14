The Webcam action takes a series of pictures within a given interval. This action works with most USB webcams.  

Class: Webcam  
Module: webcam  

**Parameters:**
* path - Path for the webcam device.
* resolution_x - Number of pixels on the x-Axis (width).
* resolution_y - Number of pixels on the y-Axis (height).
* count - Number of pictures that should be taken.
* interval - Time (in seconds) between the pictures.
* data_path - Location directory where the pictures will be stored.

**Sample Config:**
```json
"actions": [
        {
            "id": 15,
            "module": "webcam",
            "class": "Webcam",
            "params": {
            	"path": "/dev/video0",
            	"resolution_x": 640,
            	"resolution_y": 480,
            	"count": 5,
            	"interval": 1,
                "data_path": "/var/tmp/secpi_data"
            }
        }
    ]
```