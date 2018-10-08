# Acs-raspberry

This software entails the usage of a Raspberry Pi with a PiCam v2 module attached. Other modules used in the code may be ignored (such as LDR sensor). 

## What does it do?

Takes a couple of pictures trying to "find" anything resembling a NumberPlate which it then compresses and uploads to the server.

## Pre-requisits

- Python3
- Pip3
- netifaces
- requests
- pillow

## Installation

Purge the Raspberry Pi of any unwanted software
    
    sudo apt-get purge wolfram-engine
    sudo apt-get purge libreoffice*
    sudo apt-get clean
    sudo apt-get autoremove

_It should be noted that the Raspberry Pi used was running stock Raspbian_

    sudo apt install python3
    sudo apt install python3-pip
    sudo pip3 install netifaces requests pillow

    