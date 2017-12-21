# Raspberry Pi with xpt2046 LCD
In this file, I describe the steps that allowed me to configure the xpt2046 LCD on Raspberry Pi 3.
## Hardware
- Linux host computer
- Raspberry Pi 3
- micro SD card
- xpt2046 LCD

## Installation
Download the latest Raspbian image on the Raspberry Pi official website and unzip it.
```sh
$ cd Downloads
$ unzip 2017-11-29-raspbian-stretch.zip
$ sudo dd bs=4M if=2017-11-29-raspbian-stretch.img of=/dev/mmcblk0
$ sync
$ sudo umount /dev/mmcblk0*
```
## SSH configuration
Unplug the micro SD card and replug it in to see the new partitionning.  
Now we have to configure Raspbian to enable SSH connection.  
Create a new file named ssh in the boot partition to enable SSH support.
```sh
$ touch /media/$USER/boot/ssh # enable ssh support
```
Then we have to create a file named wpa_supplicant.conf in boot directory:
```sh
$ vim /media/$USER/boot/wpa_supplicant.conf # contain the WiFi configuration
```
#### wpa_supplicant.conf:
```
country=FR
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
 ssid="your-ssid"
 scan_ssid=1
 psk="your-psk"
 key_mgmt=WPA-PSK
}
```

```sh
$ sudo umount /dev/mmcblk0*
```
The micro SD card is finally ready and can be plugged in into the Raspberry Pi.

```sh
pi@raspberrypi:~ $ sudo apt-get update && sudo apt-get upgrade
pi@raspberrypi:~ $ sudo apt-get dist-upgrade
pi@raspberrypi:~ $ sudo apt-get install git
```

## LCD configuration
```sh
pi@raspberrypi:~ $ git clone https://github.com/goodtft/LCD-show.git
pi@raspberrypi:~ $ sudo chmod -R 755 LCD-show
pi@raspberrypi:~ $ cd LCD-show/
pi@raspberrypi:~ $ sudo ./LCD35-show # For 3.5inch LCD
```
The raspi will automatically reboot.

## Virtual Keyboard configuration
```sh
pi@raspberrypi:~ $ sudo apt-get install florence # install virtual keyboard
pi@raspberrypi:~ $ sudo apt-get install at-spi2-core # Needed otherwise the keyboard disappear after each key pressed
pi@raspberrypi:~ $ vim ~/.bashrc # add "setxkbmap fr" at the end for AZERTY keyboard
pi@raspberrypi:~ $ sudo reboot
```
## References
[1] https://github.com/CytronTechnologies/xpt2046-LCD-Driver-for-Raspberry-Pi  
[2] http://www.framboise314.fr/florence-un-autre-clavier-virtuel-pour-le-raspberry-pi/
