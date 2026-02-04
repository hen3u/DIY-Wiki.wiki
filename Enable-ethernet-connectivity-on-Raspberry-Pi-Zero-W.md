# Enable ethernet connectivity on Raspberry Pi Zero W
In this file, I describe the steps that allowed me to configure ethernet connectivity on a Raspberry Pi Zero W using the W5500 SPI module.

## Hardware
- Linux host computer
- Raspberry Pi Zero W
- 4GB (or more) micro SD card
- W5500 SPI module

## Installation
Download the latest Raspberry Pi OS image on the Raspberry Pi official website.
```sh
cd Downloads
lsblk
xz -dc 2025-11-24-raspios-bookworm-armhf-lite.img.xz | sudo dd bs=4M of=/dev/sdc status=progress conv=fsyn
sudo umount /dev/sdc*
```
## Configuration of the first boot
Unplug the micro SD card and replug it in to see the new partitioning.

1. Create a new file named ssh in the boot partition to enable SSH support.
```sh
touch /media/$USER/bootfs/ssh # enable ssh support
```
2. Create a userconf file with <username>:<password_hash>
```sh
touch /media/$USER/bootfs/userconf # create the default user
```

3. Update config.txt to enable spi interface and device tree overlay
```sh
vim /media/$USER/bootfs/config.txt
```
At the end add :
```
[all]

# W5500 SPI Ethernet
dtoverlay=w5500,int_pin=25,speed=30000000
dtparam=spi=on
```

4. Allows module to be loaded at startup
```sh
vim /media/$USER/rootfs/etc/modprobe.d/w5500.conf
```
Content:
```
options w5500 int_pin=25
```

```sh
sudo umount /dev/sdc*
```
The micro SD card is finally ready and can be plugged in into the Raspberry Pi.

Be patient, the first boot can take up to 2 minutes.

## Troubleshoot

How to generate a userconf file :
```
# user pi was removed for security reason
echo 'mypassword' | openssl passwd -6 -stdin
# add the following line to userconf in the boot partition
pi:$6$c70VpvPsVNCG0YR5$l5vWWLsLko9Kj65gcQ8qvMkuOoRkEagI90qi3F/Y7rm8eNYZHW8CY6BOIKwMH7a3YYzZYL90zf304cAHL
```

## References
[1] https://www.instructables.com/How-to-Use-Ethernet-on-Raspberry-Pi-Zero-W/

[2] https://pinout.xyz/pinout/io_pi_zero




