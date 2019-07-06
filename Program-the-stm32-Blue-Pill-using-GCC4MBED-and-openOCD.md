# Program stm32f103c8t6 using gcc4mbed
In this file, I describe the steps that allowed me to program a stm32f103c8t6 microcontroller  
using gcc4mbed and openocd through ST-LINK V2.

## Hardware
- Linux host computer
- stm32f103c8t6
- ST-LINK V2
- 4 female/female jumper wire

## Wiring
ST-LINK V2        STM32  
3.3V  ------- 3V3  
SWDIO ------- SWDIO  
SWCLK ------- SWCLK  
GND   ------- GND  

## Installation of gcc4mbed Compiler
First we have to clone the repository and install the toolchain:

```sh
$ git clone https://github.com/adamgreen/gcc4mbed.git
$ cd gcc4mbed
$ ./linux_install
```
Then we add the following lines to our .bashrc:
```sh
export GCC4MBED_DIR="$HOME/gcc4mbed"
export PATH="$GCC4MBED_DIR/gcc-arm-none-eabi/bin:$PATH"
```
Finally, we source .bashrc so the export takes effect
```sh
. ~/.bashrc
```

## Compile a cpp program
```sh
$ cd ~/gcc4mbed/samples/
$ mkdir example && cd example
```
Create a Makefile similar to this:
```
PROJECT         := example
DEVICES         := BLUEPILL_F103C8
GCC4MBED_DIR    := ../..
NO_FLOAT_SCANF  := 1
NO_FLOAT_PRINTF := 1
MBED_OS_ENABLE := 0

include $(GCC4MBED_DIR)/build/gcc4mbed.mk
```

```cpp
#include "stm32f103c8t6.h"
#include "mbed.h"

int main() {
    confSysClock();     //Configure system clock (72MHz HSE clock, 48MHz USB clock)

    DigitalOut  myled(LED1);

    while(1) {
        myled = 0;      // turn the LED on
        wait_ms(1000);   // 200 millisecond
        myled = 1;      // turn the LED off
        wait_ms(1000);  // 1000 millisecond
    }
}
```
go to https://os.mbed.com/users/hudakz/code/mbed-STM32F103C8T6/ and copy the following files:
- PinNames.h
- SysClockConf.cpp
- SysClockConf.h
- stm32f103c8t6.h

Now we can compile the program:
```sh
$ make
```

## Program the binary file
First we have to install openocd
```sh
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install openocd
$ openocd -f /usr/share/openocd/scripts/interface/stlink-v2.cfg -f /usr/share/openocd/scripts/target/stm32f1x.cfg  -c "reset_config none separate" -c "init" -c "reset init" -c "flash write_image erase /home/$USER/gcc4mbed/samples/example/BLUEPILL_F103C8/blink.elf" -c "reset" -c "shutdown"
```


## References
[1] https://github.com/adamgreen/gcc4mbed  
[2] https://os.mbed.com/users/hudakz/code/STM32F103C8T6_Hello/  
[3] https://os.mbed.com/users/hudakz/code/mbed-STM32F103C8T6/  




