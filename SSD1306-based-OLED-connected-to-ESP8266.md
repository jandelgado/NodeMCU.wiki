[In another article](https://github.com/jandelgado/arduino/wiki/SSD1306-based-OLED-connected-to-Arduino), I described, how an SSD1306 (SPI 4-wire mode) based OLED-Display can be connected to the arduino and controlled with the u8g library.

This article describes how the display can be connected to an ESP8266. I'll use the development board with the NodeMCU firmware running, which includes a port of the u8g library. The firmware I use have the following modules compiled in: bit, cjson, coap, file, gpio, mqtt, net, node, spi, tmr, u8g, uart, wifi, ws2812. To use the display, you'll at least need the spi, u8g, and bit modules.

Connect the display as follows to the development board:

| SSD1306| NodeMCU         |Description  |
|--------|:---------------:|------------:|
| VCC    | 3.3V            |Power supply |
| GND    | GND             |Ground       |
| D0     | D5 (=GPIO14=HSCLK) |Clock        |
| D1     | D7 (=GPIO13=HMOSI) |Data (MOSI)  |
| RES    | D0 (=GPIO16)     |Reset        |
| DC     | D4 (=GPIO2)      |Data/Command |       
| CS     | D8 (=GPIO15) 10K OHM Pull-Down to GND|Chip Select  |       

D0, D1 must be connected as described, since u8g lib uses hardware SPI of the NodeMCU board. RES, DC, CS connections can be choosen free.

  * Example Sketch 
