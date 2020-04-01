If the board has already been flashed with the firmware and you only wish to access the filesystem or REPL skip to [using REPL](#using-repl), or [accessing the filesystem](#installing-ampy).

## Install esptools
**This section is outdated! See the other page on building the firmware**
This is needed to flash the device with the microPython firmware.

Follow the installation instructions [here](https://docs.micropython.org/en/latest/esp32/tutorial/intro.html#esp32-intro) to install `esptools`.

If you are running on Linux you may need to change your permissions to access the USB ports.

To erase the flash, identify the serial port being used and use the command:

```
esptool.py --port /dev/tty.usbserial-XXXXX erase_flash
```

And to flash MicroPython:

```
esptool.py --chip esp32 --port /dev/tty.usbserial-0001 write_flash -z 0x1000 esp32-idf3-20191220-v1.12.bin
```

Note the version of MicroPython being used is esp32-idf3-20191220-v1.12.bin which can be found [here](https://micropython.org/download#esp32)

## Using REPL
To use the REPL (interactive shell) follow the instructions [here](https://docs.micropython.org/en/latest/esp8266/tutorial/repl.html)

### Linux
For Linux run the following:
```
picocom /dev/ttyUSB0 -b115200 
```

### Mac
For Mac, identify the serial port being used and run the following to open an interactive shell:

```
screen /dev/tty.usbserial-XXXX 115200 –L

```

For Mojave OS install the following.

```
https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers
```

Once installed use the following command.

```
screen /dev/tty.SLAB_USBtoUART 115200 –L
```

## Installing `ampy`
This tool allows easy access to the ESP32 filesystem.

```
pip install adafruit-ampy
```

Requires fix: https://github.com/scientifichackers/ampy/issues/19