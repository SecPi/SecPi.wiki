The Speaker uses the audio interface of the Raspberry Pi in order to play an audio file. The volume is always set to the highest setting/value. For supported audio formats please check https://www.pygame.org/docs/ref/music.html.  

Class: Speaker  
Module: speaker  

**Parameters:**
* path_to_audio - Path for the audio file to be played.
* repetitions - Number of times the audio file should be played.

**Sample config:**
```json
"actions": [
        {
            "id": 15,
            "module": "speaker",
            "class": "Speaker",
            "params": {
            	"path_to_audio": "/var/tmp/secpi/alarm.mp3",
            	"repetitions": 3
            }
        }
    ]
```