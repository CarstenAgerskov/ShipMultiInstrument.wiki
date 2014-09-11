The Ship Multi-Instrument consist of the following parts:
* 1 x Arduino Mega 2560
* 2 x RS232 to TTL breakout boards
* 1 x JY-MCU HC-06 Bluetooth FOR 5V OPERATION
* 1 x SainSmart IIC/I2C/TWI Serial 2004 20x4 LCD Module Shield For Arduino UNO MEGA R3

The Arduino Mega is used because it has three additional serial UART interfaces. I didn’t try, but I assume real hardware support (UART) are necessary for the serial lines, and the Mega offer this. SoftwareSerial library won’t work since serial data are received from several sources at the same time.
The RS232 to TTL level boards are not very critical, but they must be for 5V operation.
The HC-06 Bluetooth exists in many versions. It must support 5V operation, both for signal and power. The HC-06 exists in many versions, some are for 3.3V, some for 3.3V signal and 5V power, so take care.

I have changed the baud rate for the HC-06 to 115200 Baud. 
The HC-06 can be programmed on the TTL level input, when a Bluetooth connection is not established.
More information here http://byron76.blogspot.dk/2011/09/one-board-several-firmwares.html and an example here http://42bots.com/tutorials/hc-06-bluetooth-module-datasheet-and-configuration-with-arduino/.
In this example a HC-06 with 3.3v signals are used. Ia a board that accepts 5v signals are used the resistors are not necessary. The SoftwareSerial library used in the example does not support 115200 baud. It is possible change the baud rate from 9600 Baud to 115200 Baud with SoftwareSerial, but to program the board at 115200 Baud, it is necessary to use the (hardware) serial UART interface on the Arduino. Or another method.

A LCD display with a I2C interface is used. The I2C is a serial bus, and besides power, only two wires are needed to drive it. The LCD display above needs a special Arduino LCS software library. It is described here: http://bradsduino.blogspot.dk/2012/10/sainsmart-iici2ctwi-serial-2004-20x4.html

The drawing below shows the wiring of the Ship Multi-Instrument.

![](https://docs.google.com/drawings/d/1oqTLiHvJVuqN7gWxsY76Wco0-rTb9AFeW2SdtCHCeM4/pub?w=960&h=720)