# ESP8266 firmware upgrade to use AT commands
In this file, I describe the steps that allowed me to upgrade the firmware of my ESP8266 on Linux.

## Hardware
- Linux host computer
- ESP8266 (ESP-01)
- FTDI232 - USB/TTL 3.3V

## Prerequisites
I assume we know how to put the ESP8266 in program mode and in boot mode.

## Installation
Clone esptool repository
```sh
$ cd ~
$ git clone https://github.com/themadinventor/esptool.git
$ cd esptool/
```
Then download the latest firmware from this url, extract it and place the bin folder in esptool directory:<br> 
https://www.espressif.com/en/support/download/at
```
bin/
├── at
│   ├── 1024+1024
│   │   ├── user1.2048.new.5.bin
│   │   └── user2.2048.new.5.bin
│   ├── 512+512
│   │   ├── user1.1024.new.2.bin
│   │   └── user2.1024.new.2.bin
│   └── README.md
├── at_sdio
│   ├── 1024+1024
│   │   ├── user1.2048.new.5.bin
│   │   └── user2.2048.new.5.bin
│   ├── 512+512
│   │   ├── user1.1024.new.2.bin
│   │   └── user2.1024.new.2.bin
│   └── README.md
├── blank.bin
├── boot_v1.2.bin
├── boot_v1.6.bin
├── boot_v1.7.bin
├── esp_init_data_default_v05.bin
└── esp_init_data_default_v08.bin
```

## Upgrade the firmware
Start the ESP8266 in program mode
```
$ ./esptool.py --port /dev/ttyUSB0 flash_id
esptool.py v2.7-dev
Serial port /dev/ttyUSB0
Connecting....
Detecting chip type... ESP8266
Chip is ESP8266EX
Features: WiFi
Crystal is 26MHz
MAC: bc:dd:c2:fe:df:8b
Uploading stub...
Running stub...
Stub running...
Manufacturer: 85
Device: 6014
Detected flash size: 1MB
Hard resetting via RTS pin...
```
Note that the flash size is 1M we will use this info in the next step.

```
$ ./esptool.py --port /dev/ttyUSB0 write_flash --flash_size 1MB 0x00000 bin/boot_v1.7.bin 0x01000 bin/at/512+512/user1.1024.new.2.bin 0xFC000 bin/esp_init_data_default_v08.bin 0xFE000 bin/blank.bin
```
Addresses need to suit the target (here it is for ESP8266 with 1MB flash size).

## Check that AT commands are working
Start the ESP8266 in boot mode
```sh
$ picocom -b 115200 /dev/ttyUSB0
AT  #press enter then CTRL+j

OK
```

## References
[1] http://karibe.co.ke/2018/10/how-to-flash-the-latest-firmware-into-the-esp8266-board-in-linux-using-esptools/<br>
[2] https://www.espressif.com/en/support/download/at<br>
[3] https://os.mbed.com/users/sarahmarshy/notebook/esp8266-standalone-module----firmware-update/<br>
[4] https://nodemcu.readthedocs.io/en/master/flash/<br>




