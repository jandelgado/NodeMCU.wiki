# ESP8266-01

## Overview 
The ESP8266-01 is a very cheap (<3 EUR) and tiny board you can use in your projects to get WIFI/Internet connectivity. This is the smallest available board of the ESP8266 board series. 

Technical details:
  * features Espressif Systems ESP8266 SoC, which includes 32Bit RISC CPU with WiFi and full TCP/IP stack
  * Supports staion and access point mode 
  * 512Kbit flash memory
  * 8 pin header on board
  * low power consumption
  * 2 GPIOs 
  * ... [go to the ESP8266 wiki for more information](https://github.com/esp8266/esp8266-wiki/wiki)

The default firmware is rather simple and uses AT-commands to set up the chip. Using the [NodeMCU firmware](https://github.com/jandelgado/NodeMCU/blob/master/README.md), the chip can be programmed in Lua, which comes along with useful libraries (e.g. u8g, ws2812, etc.). 
 
The board has two modes: 
  * a normal mode where it answers your requests or runs a Lua application
  * a flashing mode which allows to flash a new firmware on the board.

There are many description out there on how to select the two modes described above. However most of them did not work for me. Below I describe the setups that worked for me.  

## Pinout 
![ESP8266-01 flash mode](images/esp8266-01.png)

## Entering Flash Mode (aka bootloader mode)
To enable flash/bootloader mode, GPIO0 must be connected to GND during startup.

![ESP8266-01 flash mode](images/esp8266-01-flashing.png)

| ESP8266-01 PIN  | Connect to |
| ------------- | ------------- |
| RX            | TX |
| TX            | RX  |
| GND           | GND  |
| VCC           | VCC  |
| GPIO0         | GND  |
| RST (Reset)   | to VCC with 1K Resistor  |
| CH_PD (Chip enable) | to VCC with 1K Resistor  |

Note that the board operates at 3.3 Volts and therefore you might need a level shifter if you are going to connect it to 5V sources.

An usb-to-serial adapter often can not supply enough power for the ESP8266. Consider connecting the ESP8266 VCC and GND pins to an external power supply (3.3V).

## Flashing with esptool
To flash the [NodeMCU firmware](https://github.com/nodemcu/nodemcu-firmware), I used the [esptool, available here](https://github.com/themadinventor/esptool).  
```
  $ python esptool.py --port /dev/ttyUSB0 write_flash /tmp/nodemcu_integer_0.9.6-dev_20150704.bin
```

# Normal Operation Mode
Difference to flash mode is, that GPIO0 is now on high state:

![ESP8266-01 flash mode](images/esp8266-01-std.png)

| ESP8266-01 PIN  | Connect to |
| ------------- | ------------- |
| RX            | TX (optional)|
| TX            | RX (optional)|
| GND           | GND  |
| VCC           | VCC (3.3V) |
| GPIO0         | to VCC with 1K Resistor  |
| RST (Reset)   | to VCC with 1K Resistor  |
| CH_PD (Chip enable) | to VCC with 1K Resistor  |


## Problems with FTDI232 USB to serial board
With my FTDI232 board I encountered the problem, that the flashing process always stopped after 7% at address 0x00007000. After I did some research, that seems to be a problem with the FTDI232 board (note: ESP8266 had it's own power supply during flashing). I found out that setting the ESP_FLASH_BLOCK constant to a smaller value (e.g. 64) solves the problem (see my repository for a patched version of esptool). 

Update 10/2016:
  * one of my FTDI232RL board is not able to flash the ESP8266-01 at all (not even with changed flash block sizes). An identical FTDI232RL boards runs without problems.
  * flashing was also successful with a PL2303 based usb-to-serial adapter


