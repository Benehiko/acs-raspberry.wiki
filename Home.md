# Acs-raspberry

This software entails the usage of a Raspberry Pi with a PiCam v2 module attached. Other modules used in the code may be ignored (such as LDR sensor). 

## What does it do?

Takes a couple of pictures trying to "find" anything resembling a NumberPlate which it then compresses and uploads to the server.

## Pre-requisits

Apt Debian packages:

- Python3
- Pip3
- python-opencv

Python3 packages:

- netifaces
- requests
- pillow
- opencv-python
- imutils

## Installation

**It should be noted that the Raspberry Pi used was running stock Raspbian**

Purge the Raspberry Pi of any unwanted software
    
    sudo apt-get purge wolfram-engine
    sudo apt-get purge libreoffice*
    sudo apt-get clean
    sudo apt-get autoremove

_No Graphical User Interface is required for this software to be functional - except for debugging and using some command line parameters_

[More purging here](https://project.altservice.com/issues/418)

[... And here](https://raspberrypi.stackexchange.com/questions/50247/how-do-i-remove-python-games-from-raspbian#50251)

_As a pre-caution, if the software complains and for some reason Raspbian didn't come with python, python3 or numpy, use the following_

    sudo apt install python3
    sudo apt install python3-pip
    sudo pip3 install numpy

_Actual Installation_
    
    sudo apt install libatlas-base-dev libjasper-dev libqtgui4 python3-pyqt5 qt4-default libjpeg8-dev libtiff4-dev libjasper-dev libpng12-dev
    sudo pip3 install netifaces requests pillow opencv-python imutils
 
**For gstbase error** 

[gstreamer](https://packages.debian.org/wheezy-backports/gstreamer1.0-plugins-base-apps)

    sudo apt install gstreamer1.0-x

_Enable PiCam v2_

    sudo apt-get update
    sudo apt-get upgrade
    sudo raspi-config

then select "enable" and run a test

    raspistill -v -o test.jpg

[Source](https://www.raspberrypi.org/documentation/configuration/camera.md)

    