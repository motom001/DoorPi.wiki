## Requirements
* Raspberry Pi (or another single board computer) with a SD-Card, Power-Supply and installed OS. This tutorial is based on an excisting installation of Raspbian ([download and installation](https://www.raspberrypi.org/downloads/))
* Soundcard like this: USB 2.0 Headset-Adapter (http://www.conrad.de/ce/de/product/872300), to plugin in microphone and speaker
* recommended: SIP-Server. For video transmission VP8 passthrough has to be supported.
* optional: relay for the door opener or any toher hardware, through GPIO (with an relay module) or PiFace Digital
* optional: Webcam for video transmission (e.g. Raspberry Pi Cam)
* optional: RFID-module, at the moment only the RDM6300 is supported

_Note: The installation-script for automatic installation is obsolete and only compatible with the PJSUA library. Until the scipt is update, please install DoorPi manuelly._
***
## manual installation
### installation of dependeces 
#### Python daemon
To run doorpi as service on startup, you need to install the python daemon package:

    sudo apt-get install python-daemon

#### SIP-library
You can use DooPir with two different librarys for SIP. But at the moment only one works 100%. You should use Linphone Python. Aditionally the developer is focused on linphone (it's the only way to use video)
##### Linphone Python
You can find the detailed instructions here: [Raspberrypi:start](https://wiki.linphone.org/wiki/index.php/Raspberrypi:start)

These are the commands summarized, to install the newest version:

    wget http://linphone.org/releases/linphone-python-raspberry/linphone4raspberry-3.8.0-cp27-none-any.whl
    sudo apt-get install python-setuptools
    sudo easy_install pip
    sudo pip install wheel
    sudo pip install --upgrade pip
    sudo pip install linphone4raspberry-3.8.0-cp27-none-any.whl

##### alternative PJSUA Pyhton Modul
see the script below
***

## Install software by script (old manual)
### Installation of the OS Raspbian
1. Load the newest Version von Raspbian from: [raspberrypi.org](http://downloads.raspberrypi.org/raspbian_latest)
2. Follow the installation instructions from: [raspberrypi.org image installation](http://www.raspberrypi.org/documentation/installation/installing-images/README.md)
3. Put the card in to your Raspberry Pi and run it on
4. Your Pi should now work. For further configuration options look at [raspberrypi.org configuration Raspbian](http://www.raspberrypi.org/documentation/configuration/raspi-config.md) (If your SD card has more than 4GB you should expand your file system

### Installation of DoorPi
1. Copy the script with `wget http://raspberrypi.roxxs.org/EPSPi/packs/DoorPI.sh`
2. Make the file executable with `sudo chmod +x /home/pi/DoorPI.sh`
3. Now start the installation with `sudo ./DoorPI.sh`
4. Follow the on-screen instructions. (Install the "Abhängigkeiten" and "DoorPi", optional "PiFace")
5. Wait until the installation is finished. This may take a while.
6. Now you can edit your configuration with `sudo nano /home/DoorPI/conf/doorpi.cfg`

short form for downloading the installer and starting the script:
```
sudo apt-get install -y wget && 
wget http://raspberrypi.roxxs.org/EPSPi/packs/DoorPI.sh && 
sudo chmod +x DoorPI.sh && 
sudo ./DoorPI.sh
```

Navigation-tree inside the script:
* [O]S Menue
 * [O]s upgrade
 * [F]irmware upgrade
 * [R]eboot
 * [] zurueck zum Hauptmenü - back to the main menu 
* [A]bhaengigkeiten installieren - install dependencies
 * [A]bhaengigkeiten installieren - install dependencies
 * [T]mpfs installieren - install tmpfs
 * [P]iface installieren - install PiFace
 * [] zurueck zum Hauptmenü - back to the main menu
* [D]oorPi installieren - install DoorPi
* [R]eboot
* [] Beenden - quit