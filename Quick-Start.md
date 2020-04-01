## Basics
To start using the SmartBadge, simply turn it on and within seconds the display
should light up. You can use the buttons to navigate through menus and perform
various actions.

The device is battery powered, although the USB programming port can also be
used to apply power.

## Adding / Modifying Software
In theory you can use many tools to put files onto the SmartBadge, although we
have found `ampy` to work the best. **This may have changed since this was
written**, so feel free to give other tools, such as `esptool`, a go.

Under Linux, using `ampy` you would place a file on the SmartBadge by running
the following command on a terminal:
```
ampy -p /dev/ttypUSB0 <filename>
```

You may need to replace `ttyUSB0` with a different USB port, if other devices
are connected to your computer.

## Micropython REPL prompt
Micropython has a REPL (Read-eval-print-loop) prompt much the same as standard
Python. This can be accessed by using a serial connection to the SmartBadge. The
REPL allows running commands interactively on the SmartBadge, which is a good
way to test any new code.

To use the REPL:
1. Connect the SmartBadge to a computer via a USB cable
2. Open a serial connection to the SmartBadge
3. Start using the REPL

### How to set up a serial connection
There are many tools available for this, such as `picocom` (for a Linux
terminal), or [TeraTerm](https://osdn.net/projects/ttssh2/releases/), for those
who prefer a graphical interface.

You may find that the connection does not start, in this case try restarting the
SmartBadge, or just unplugging and replugging in the USB cable.

Standard settings for the serial connection are summarised below:

| Parameter    | Value        |
| ------------ | ------------ |
| Port (Linux) | /dev/ttyUSB0 |
| Baud Rate    | 115200       |

To connect to the SmartBadge on Linux using `picocom` you would run the
following on a terminal:
```
picocom /dev/ttyUSB0 -b115200
```
