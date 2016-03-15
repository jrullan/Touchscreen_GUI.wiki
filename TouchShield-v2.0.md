Seeedstudio's TouchShield v2.0 is a 320x240 pixels TFT resistive touchscreen.

The pins used are:

1. A0-A3 - These pins are used by the resistive touchscreen membrane to calculate the position of the press.
2. D4 - SD Card and screen SPI Chip Select
3. D5 - SD Card and screen SPI Chip Select
4. D6 - Data/command control
5. D7 (optional)- Backlight On/Off Control (Need to remove a jumper in the back)
6. D11 - SPI (MOSI)
7. D12 - SPI (MISO)
8. D13 - SPI (SCK)

Pins Available:

1. D0
2. D1
3. D2 - (Interrupt 0)
4. D3 - (Interrupt 1) and PWM
5. D8
6. D9 - PWM
7. D10 - (SPI CS - Not used by the shield) and PWM
8. A4
9. A5

### Using the pins

To make your project useful you'll probably need to use several I/O's. There are 7 digital I/O's and 2 analog I/O's available in an arduino uno as shown above. 

With the use of a screw terminals shield these pins are easily accessible.  See below. 

![](https://github.com/jrullan/Touchscreen_GUI/blob/master/images/20160314_222328-1.jpg)