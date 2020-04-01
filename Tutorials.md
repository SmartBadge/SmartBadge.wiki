# Screen
### Micro-python demo
https://github.com/loboris/MicroPython_ESP32_psRAM_LoBo/wiki/display

To setup the ILI9341 display with the ESP32 make the following connections. These are the connections used to initialise the display in the code.

Connections:

| Display  |  ESP32           |
|----------|------------------|
| Vcc      |   3V3        |
| GND      |   GND            |
| CS       |   Pin 18         |
| RESET    |   Pin 5          |
| AO       |   Pin 19         |
| SDA      |   MOSI (Pin 13)  |
| SCK      |   SCK (Pin 14)   |
| LED      |   Pin 23          |

### Accelerometer
https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/python-circuitpython
_Uses circuit python but similar enough_