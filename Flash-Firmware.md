The firmware can be flashed using the pre-built binary available [here](https://github.com/Andrew-Ritchie/Smart-Badge/blob/master/firmware.bin).

## Dependencies
Ensure you have installed the Python `esptool` package by e.g. running:
```
pip3 install esptool.py
```

## Firmware
Flash the device using the [prebuilt frmware](https://github.com/Andrew-Ritchie/Smart-Badge/blob/master/firmware.bin) with the following command (on Linux):
```
esptool.py --port /dev/ttyUSB0 write_flash 0x00001000 firmware.bin
```