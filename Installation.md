This page describes how to install SecPi on your own Raspberry PI. The guide will show you how to prepare the requirements, download the project and install it on your system.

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
* `rabbitmq-server`: Message Queueing Server (communication between manager, webinterface and worker)
* `python-pip`: installation tool for python modules
* `python-dev`: required for netifaces python module

To install on debian/raspbian:
```
apt-get update
apt-get install rabbitmq-server python-pip python-dev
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
For an always up to date list see [the source code](/dgray10/SecPi/blob/master/requirements.txt).

