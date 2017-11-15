# Raspberry Pi Zero W as multi usb-gadget
In this file, I describe the steps that allowed me to configure a Raspberry Pi Zero W in usb-gadget mode with serial, rndis and mass storage support working at the same time.
## Hardware
- Linux host computer
- Raspberry Pi Zero W (works with Raspberry Pi A, A+ and Zero)
- 4GB (or more) micro SD card
- USB OTG adapter cable

## Installation
Download the latest Raspbian image on the Raspberry Pi official website and unzip it.
```sh
$ cd Downloads
$ unzip 2017-09-07-raspbian-stretch-lite.zip
$ sudo dd bs=4M if=2017-09-07-raspbian-stretch-lite.img of=/dev/mmcblk0
$ sync
$ sudo umount /dev/mmcblk0*
```
## Configuration of the USB connection
Unplug the micro SD card and replug it in to see the new partitionning.
Now we have to configure Raspbian to enable SSH connection over USB.
Create a new file named ssh in the boot partition to enable SSH support.
```sh
$ touch /media/$USER/boot/ssh # enable ssh support
```
Then we have to edit config.txt to add **dtoverlay=dwc2** at the end of the file.
```sh
$ vim /media/$USER/boot/config.txt
```
And finally, you need to edit cmdline.txt to add **modules-load=dwc2,g_ether** after **rootwait**.
```sh
$ vim /media/$USER/boot/cmdline.txt
```

```sh
$ sudo umount /dev/mmcblk0*
```
The micro SD card is finally ready and can be plugged in into the Raspberry Pi.

## Configuration script for usb-gadget
Now you can connect the USB OTG adapter cable from your Raspberry Pi Zero to your computer. Be careful, you need to use the USB port in the middle not the power USB port.

Go to your network manager and edit the new wired network connection that appeared. You have to configure IPV4 address as link local only.
```sh
$ ssh pi@raspberrypi.local # Default login: pi password: raspberry
```

Edit cmdline.txt and remove the following parameter from the file: **modules-load=dwc2,g_ether**.
```sh
pi@raspberrypi:~ $ sudo vim.tiny /boot/cmdline.txt
```
Then, we have to write a script to configure our gadgets.
```sh
pi@raspberrypi:~ $ sudo vim.tiny /boot/create-usb-gadgets
pi@raspberrypi:~ $ sudo chmod +x /boot/create-usb-gadgets
```

#### create-usb-gadgets:
```sh
#!/bin/sh

# Load libcomposite
modprobe libcomposite

# Custom config
MANUFACTURER="manufacturer"
SERIAL="serial"
PRODUCT="product"
CONFIGURATION="configuration"
HOST="xx:xx:xx:xx:xx:xx"
DEVICE="yy:yy:yy:yy:yy:yy"

# Create mass_storage partition if not created yet
if [ ! -f /home/pi/host.img ]; then
  dd if=/dev/zero bs=1M count=16 of=/home/pi/host.img
  mkfs.ext4 /home/pi/host.img
fi

# Create a gadget called usb-gadgets
cd /sys/kernel/config/usb_gadget/
mkdir -p usb-gadgets
cd usb-gadgets

# Configure our gadget details
echo 0x1d6b > idVendor # Linux Foundation
echo 0x0104 > idProduct # Multifunction Composite Gadget
echo 0x0100 > bcdDevice # v1.0.0
echo 0x0200 > bcdUSB # USB2

mkdir -p strings/0x409

echo $SERIAL > strings/0x409/serialnumber
echo $MANUFACTURER > strings/0x409/manufacturer
echo $PRODUCT > strings/0x409/product

# functions
mkdir -p functions/rndis.usb0
mkdir -p functions/acm.usb0
mkdir -p functions/mass_storage.usb0

# RNDIS gadget
echo $HOST > functions/rndis.usb0/host_addr
echo $DEVICE > functions/rndis.usb0/dev_addr

# Mass-storage gadget
echo /home/pi/host.img > functions/mass_storage.usb0/lun.0/file

# Serial gadget
# Just enable serial by using: sudo systemctl enable getty@ttyGS0.service

# Config
mkdir -p configs/c.1/strings/0x409
echo $CONFIGURATION > configs/c.1/strings/0x409/configuration
echo 250 > configs/c.1/MaxPower

ln -s functions/rndis.usb0 configs/c.1/
ln -s functions/acm.usb0 configs/c.1/
ln -s functions/mass_storage.usb0 configs/c.1


# End functions
ls /sys/class/udc > UDC
```
## Autostart usb-gadget service at boot
```sh
pi@raspberrypi:~ $ sudo vim.tiny /etc/systemd/system/create-usb-gadgets.service
```
#### create-usb-gadgets.service:
```sh
[Unit]
Description=Create USB gadgets

[Service]
Type=oneshot
ExecStart=/boot/create-usb-gadgets
StandardInput=tty
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```sh
pi@raspberrypi:~ $ sudo systemctl daemon-reload
pi@raspberrypi:~ $ sudo systemctl enable create-usb-gadgets
pi@raspberrypi:~ $ sudo reboot
```

## References
[1] http://irq5.io/2016/12/22/raspberry-pi-zero-as-multiple-usb-gadgets/
[2] https://github.com/ckuethe/usbarmory/wiki/USB-Gadgets
[3] http://andrewnicolaou.co.uk/posts/2016/pi-zero-midi-3-two-things-at-once
[4] https://www.kernel.org/doc/Documentation/ABI/testing/
[5] https://www.kernel.org/doc/Documentation/usb/gadget_configfs.txt
[6] http://isticktoit.net/?p=1383
[7] https://www.rmedgar.com/blog/using-rpi-zero-as-keyboard-setup-and-device-definition




