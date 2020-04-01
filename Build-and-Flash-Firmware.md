These instructions are for building an flashing the firmware needed for the SmartBadge to the ESP32.
You may need to install the [communications tools](https://github.com/Andrew-Ritchie/Smart-Badge/wiki/communication-with-ESP32) before proceeding

## Installing Dependencies

```sh
sudo apt-get install build-essential libreadline-dev libffi-dev git pkg-config libsdl2-2.0-0 libsdl2-dev python
git clone --recurse-submodules https://github.com/littlevgl/lv_micropython.git
git clone https://github.com/espressif/esp-idf.git
cd esp-idf
git checkout <Current supported ESP-IDF commit hash>
git submodule update --init --recursive
```
To find the correct hash run the `make -C ports/esp32 LV_CFLAGS="-DLV_COLOR_DEPTH=16 -DLV_COLOR_16_SWAP=1" BOARD=GENERIC_SPIRAM deploy` command and possible hashes will be displayed.

**Note: The V4.x esp-idf must be selected for Bluetooth to work properly.**

Install the [ESP-IDF toolchain](https://docs.espressif.com/projects/esp-idf/en/stable/get-started/linux-setup.html).

## Build and Flashing the Firmware
This will build the firmware and then immediately try to connect to the board for flashing (`connecting` will appear in the terminal). Whilst connecting you may need to press the `BOOT` button until the flashing process starts.

### Erase any old firmware

```sh
esptool.py --port /dev/ttyUSB0 erase_flash
```

### Build and flash new firmware
```sh
cd lv_micropython
make -C mpy-cross
make -C ports/esp32 LV_CFLAGS="-DLV_COLOR_DEPTH=16 -DLV_COLOR_16_SWAP=1" ESPIDF=<path to esp-idf directory> deploy
```

(You can add the toolchain to your path by executing `export PATH="$HOME/esp/xtensa-esp32-elf/bin:$PATH"`