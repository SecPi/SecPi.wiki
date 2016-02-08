This page describes how to install SecPi on your own Raspberry Pi. The guide will show you how to prepare the requirements, download the project and install it on your system.

# Download the Project
You first have to download the source code of the project. There are two ways to do this:

## Download from Release Page
You can download the latest stable release from the [releases page](https://github.com/dgray10/SecPi/releases) on Github. 
![download from releases page](http://i.imgur.com/VTxR7pN.png)
Just download the attached source code either as zip or tar.gz file. Then extract the file to a folder of your liking. This won't be the final installation location, so you can extract it for example to your home directory.

## Clone Git Project
You can clone the Git project with the following command:
```
git clone https://github.com/dgray10/SecPi.git
```
This will download the latest version of the project into a folder with the name `SecPi` (you can define this folder as additional argument to the `git clone` e.g.: `git clone <url> <folder>`). This won't be the final installation location, so you can clone it, for example, in your home directory.

If you don't have git installed you can install it using your distributions package manager (e.g.: on Raspbian `apt-get install git`).

## Download latest snapshot from Github
You can also download the latest snapshot from the Github page. On the main page click on the "Download ZIP" button.
![Download latest snapshot](http://i.imgur.com/rblhzXS.png)
After downloading the file, extract it to a folder of your liking. This won't be the final installation location, so you can extract it for example to your home directory.

# Install Requirements
This section describes which requirements need to be installed before the installation and which will be installed during the installation.

## Required OS Packages

The following packages are required before the installation:
* `rabbitmq-server`: Message Queueing Server (communication between manager, webinterface and worker). **Only required on manager!**
* `python-pip`: installation tool for python modules
* `python-dev`: required for netifaces python module

To install on debian/raspbian:
```
apt-get update
apt-get install python-pip python-dev
apt-get install rabbitmq-server
```

## Installed Python Packages
Following packages will be automatically installed during the installation using pip:
```
CherryPy>=3.8.0
CherryPy-SQLAlchemy>=0.5.2
Mako>=1.0.1
pika>=0.9.14
python-dateutil>=1.5
pytz
SQLAlchemy>=1.0.4
tweepy
logging
netifaces
```
For an always up to date list see [the source code](../blob/master/requirements.txt).

# Install SecPi
To install SecPi on your system simply start the `install.sh` script inside the previously downloaded folder.
```
Mon Feb 08 14:44:15 root@raspberrypi2 on /dev/pts/0
~/secpi/dev# ./install.sh 
  _________            __________.__                    
 /   _____/ ____   ____\______   \__|                   
 \_____  \_/ __ \_/ ___\|     ___/  |                   
 /        \  ___/\  \___|    |   |  |                   
/_______  /\___  >\___  >____|   |__|                   
        \/     \/     \/                                
.___                 __         .__  .__                
|   | ____   _______/  |______  |  | |  |   ___________ 
|   |/    \ /  ___/\   __\__  \ |  | |  | _/ __ \_  __ \
|   |   |  \\___ \  |  |  / __ \|  |_|  |_\  ___/|  | \/
|___|___|  /____  > |__| (____  /____/____/\___  >__|   
         \/     \/            \/               \/       
...
```

## Installation Parameters
The installer will ask you some things which are required for the installation. The following list describes what the entered values are used for. Don't worry you won't have to read all this text before the installation. Just start the installation and if one options isn't clear check this list for its meaning.

* **User and Group for SecPi:** This is the user under which secpi should run. Normally this will be the user and group `root` because SecPi will most likely require access to the GPIO ports.
* **Installation Type:** There are three installation types available
  * **_Complete installation:_** This will install the manager, webinterface and worker. For a new setup this will probably the best choice.
  * **_Management Installation:_** This will only install the manager and webinterface. This can be used if the current Raspberry Pi doesn't have any sensors (e.g.: GPIO sensor) or actions (e.g.: webcam) attached. 
  * **_Worker Installation:_** This should be used if you want to add another worker to your setup. It will only install the worker component on your Raspberry Pi.
* **RabbitMQ Server IP and Port:** This is the IP and Port of the of the RabbitMQ Server. If this is a new complete/manager installation this will be the IP address of the current system. If you are installing an additional worker, this will be the IP address of the manager. The port will default to 5671, which in most cases will be correct.
* **RabbitMQ User and Password:** SecPi uses this user and password to connect to the RabbitMQ Server. On a manager installation the user will be created and the required permissions will be set using `rabbitmqctl`.
* **Generate CA and certificates?** SecPi uses SSL/TLS encrypted connections to the RabbitMQ Server to communicate securely over the network. The webinterface is also served via HTTPS. The encryption requires valid certificates to validate the identity of the clients (our scripts) and the server. If `yes` is choosen for this option a new _Certificate Authority_ will be generated inside the SecPi installation folder. This CA will then be used to automatically generate and sign certificates for SecPi. 
  * **_CA Domain:_** This is the domain name used for the certificate authority. If you have an existing DNS infrastructure you might want to set this to something specific, else you can leave the default of `secpi.local`. The only part where this might be important is the webinterface. The browser will show you a certificate error if the url you use to access the webinterface isn't the same as the name+domain of the certificate. This doesn't break the encrypted connection but will show you a warning in your browser, which you can accept/skip.
  * **_Webserver Certificate Name:_** The name for the webserver certificate. If you are using DNS entries you should use the hostname of your Raspberry Pi. If you access your Pi with its IP address this isn't important and can be something like `web`. Some names are already reserved because they will be used to generate the client certificates for the RabbitMQ service. Currently the following names are reserved:
    * `manager`
    * `webui`
    * `mq-server`
    * `worker1`
* **Webinterface User and Password:** You have to authenticate yourself before you can access the SecPi webinterface. The user you specify here can then be used to access the webinterface. After the installation you can change the password and add users using the webinterface itself. For more information see [the webinterface wiki page](Webinterface).
* **RabbitMQ Config:** If this is a new installation and you didn't have previously used RabbitMQ we can configure the RabbitMQ service for your. This will copy a small config file with the SSL configuration to `/etc/rabbitmq`. 

## What is installed?
So what will the installation do with your system?

SecPi will by default be **installed** to
```
/opt/secpi
```

The **data that is generated** (like alarm data, webcam images etc.) will be written to
```
/var/tmp/secpi
```

**Log files** are created under
```
/var/log/secpi
```

**PID Files** are created under
```
/var/run
```
starting with `secpi-`

Depending on your choices the following files and folders will be created inside the `/opt/secpi` folder.
* `manager`: Contains the source files for the manager.
* `webinterface`: Contains the source files for the webinterface.
* `worker`: Contains the source files for the worker.
* `tools`: Common source files for all three parts (like db utils etc.).
* `certs`: Folder for all the certificates. This is also created, even if the CA isn't generated by us, because certificates are loaded relative to this path.
* `certs/ca`: Folder for the Certificate Authority that can be automatically generated.
* `gen_cert.sh`: Script to generate and sign a certificate using the generated CA. Requires two parameters:
  * Certificate Name: the Subject/Common Name of the certificate (including the domain!)
  * Extensions: Either `client` or `server`, depending on the use of the certificate. For worker certificates this should be `client`. Only for webinterface or RabbitMQ server is `server` required (but this certificates should have already been generated for you).
* `logging.conf`: Python logging config.
* `data.db`: SQLite Database file which contains the config.


