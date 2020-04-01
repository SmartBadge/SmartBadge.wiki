This page documents the software on the SmartBadge.

## Structure
File structure

## Modules
<!-- --------------------------------------------- Bluetooth -->
<details>
<summary><b>Bluetooth</b></summary>

 ### `lib.ext.bt.btcomms`

 The Bluetooth classes on the SmartBadge use the UART service type, so any device broadcasting on Bluetooth as UART is, in theory, compatible.

 #### `BlueCommMaster`
> ##### `BlueCommMaster()`
> Constructs a master Bluetooth node.

> ##### `BlueCommMaster.connect(addr_type, addr)`
> Connect to a discovered device. Takes the result of the `detected_devices()` method as its input.

> ##### `BlueCommMaster.detected_devices()`
> Returns a list of all the detected devices as a list of tuples containing the address type and the address. This call waits until the last scan operation has completed.

> ##### `BlueCommMaster.irq(fn)`
> Registers the function `fn` as the interrupt callback for when the device receives data.

> ##### `BlueCommMaster.scan()`
> Starts the scanning process to find available devices.

> ##### `BlueCommMaster.send(data)`
> Sends `data` to the connected slave.

 #### `BlueCommSlave`
 > ##### `BlueCommSlave()`
 > Constructs a slave Bluetooth node.

 > ##### `BlueCommMaster.irq(fn)`
 > Registers the function `fn` as the interrupt callback for when the device receives data.

 > ##### `BlueCommMaster.send(data)`
 > Sends `data` to the connected master.
</details>

<!-- --------------------------------------------- Sensors -->
<details>
<summary><b>Sensors and Buttons</b></summary>

 ### `lib.ext.sensors`

 This module contains classes for sensors and the input buttons.

 #### `Accelerometer`
> ##### `Accelerometer()`
> Initialises an lis3dh style accelerometer for use via an I<sup>2</sup>C connection.

> ##### `Accelerometer.get_values()`
> Returns a tuple with the x, y, and z channels for acceleration

> ##### `Accelerometer.get_value_x()`
> Returns the acceleration in the x direction.

> ##### `Accelerometer.get_value_y()`
> Returns the acceleration in the y direction.

> ##### `Accelerometer.get_value_z()`
> Returns the acceleration in the z direction.

 #### `Button`
> ##### `Button(pin, active=1)`
> Initialises a button object with the GPIO `pin`. The pin can be set to be active-high (1) or active-low (0) using the `active` argument. By default this is set to active-high.

> ##### `Button.get_value()`
> Returns the current value of the button.

> ##### `Button.set_callback_edge(fn)`
> Sets a callback function, `fn` to be called once when the button is pressed. Holding the button down does **not** repeatedly trigger the callback.

 #### `Buttons`
 A container class for the buttons on the SmartBadge. Each button may be accessed via the fields of this class.
 > ##### `Buttons(up, down, left, right, a, b, x, y)`
 > Initialises the eight buttons present on the SmartBadge. The parameters are the GPIO pin numbers to be used for the buttons.

</details>

<!-- --------------------------------------------- Example -->

<details>
<summary><b>Applications</b></summary>

### `lib.app`

This handles some of the LittlevGL overhead to make the process of creating applications a bit more streamlined for users

 #### `App`
> ##### `App(self, name, display, buttons, timer, **kwargs)`
> Constructs a new app.\
> `name` - A string to identify the application \
> `display` - The ILI9341 display device object as created in the above example\
> `buttons` - The peripheral buttons to be used for the device\
> `timer` - A simple timer which is often useful for applications\
> `**kwargs` - Pass button callbacks using this as shown for the MainMenuApp example\

> ##### `App.set_title(self, title, font_size=None)`
> Display a title at the top of the app screen\
> `title` - The string to display\
> `font_size` - Specify as 28 to have larger text, or don't specify for default size\


> ##### `App.add_item(self, name, item, selectable=False)`
> Add a widget to the screen
> `name` - A string to identify the widget\
> `item` - The widget object. This can be one of the many widgets pre-included in `lib.ext.screen.widgets` or custom created using LittlevGL documentation. More details about widgets can be found in ____\
> `selectable` - Set this to be true if the widget should be able to be clicked\

> ##### `App.get_cont(self)`
> Return the container widget for further customisation of app

> ##### `App.load_screen(self)`
> Call this after creating the application to display it on the device

> ##### `App.set_buttons(self, btn_left, btn_right, btn_up, btn_down, btn_a, btn_b, btn_x, btn_y)`
> Used internally in the initialiser to specify callbacks for each of the buttons if provided
</details>


<!-- --------------------------------------------- Example -->
<details>
<summary><b>Example</b></summary>

 ### `path.to.module`

 Optional overview of the module.

 #### `ClassInModule`
> ##### `ClassInModule()`
> Description for constructor

> ##### `ClassInModule.method(argument)`
> Description for method of constructor

</details>
