**Previous Step:** [Downloading the Project](Installation Download)


This section describes which requirements need to be installed before the installation and which will be installed during the installation.

## Required OS Packages

The following packages are required before the installation:
* `rabbitmq-server`: Message Queueing Server (communication between manager, webinterface and worker). **Only required on manager!**
* `python-pip`: installation tool for python modules
* `python-dev`: required for netifaces python module
* `usb_modeswitch`: required if you want to use a usb modem for SMS notifications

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


**Next Step:** [Installing SecPi](Installation SecPi)