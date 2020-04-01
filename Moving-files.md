** Not up to date **

We recommend using the [`ampy`]() **[TODO: add link to ampy docs]** tool to move files onto the ESP.

## Quick start
If you are new to the world of microcontrollers this may seem a little daunting; don't worry.
To copy a file onto the ESP simply run:
```sh
ampy -p <Port> put <File name>
```


## Copying directories
We ave noticed, that there are sometimes problems with moving entire directories. Often some files do not get updated, but there is an easy solution. Run the following commands to move all SmartBadge files onto the board:
```sh
# Delet all files on the ESP (it throws an error, but that can safely be ignored)
ampy -p /dev/ttyUSB1 rmdir /
# Copy all files onto the board
ampy -p /dev/ttyUSB0 put SmartBadge/ /
```
Make sure you replace `/dev/ttyUSB0` with the port you have the board connected to.