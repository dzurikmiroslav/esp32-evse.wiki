Script capability allows custom functionality of controller, is based on [Berry scripting language](https://berry-lang.github.io/).

Script settings are in web interface, when you can enable/disable script VM and edit script content. Script content is loaded on controller startup, after enabling or click on reload button. Content is executed once, when you need continuously executing functionality there are drivers.

In addition to the standard Berry functionality, there is API for controlling evse.

## `evse` module

Use with `import evse`. Root level module, for controlling charging controller.

| Function | Description |
|---|---|
| evse.state | Get  state (int), possible values `evse.STATE_A`, `evse.STATE_B1`, `evse.STATE_B2`, `evse.STATE_C1`, `evse.STATE_C2`,  `evse.STATE_D1`, `evse.STATE_D2`, `evse.STATE_E`, `evse.STATE_F` |
| evse.enabled | Get charging enabled (bool) |
| evse.set_enabled | Set charging enabled (bool) |
| evse.charging_current | Get charging current in A*10 (int) |
| evse.set_charging_current | Set charging current in A*10 (int) |
| evse.power | Get charging power in W (int) |
| evse.charging_time | Get session time in s (int) |
| evse.consumption | Get consumption in Wh (int) |
| evse.voltage | Get voltages in V (list real) |
| evse.current | Get current in A (list real) |
| evse.add_driver | Add driver (driver) |
| evse.remove_driver | Remove driver (driver) |
| evse.delay | Delay for given ms (int) |

### Driver

Driver is object instance which has predefined event methods there is no super class from creating driver. 

* `loop`: called every script task loop, approx 50ms
* `every_100ms`: called every 100ms
* `every_250ms`: called every 250ms
* `every_1s`: called every second

Example:
```berry
import evse
import aux

class MyDriver
  def every_1s()
    evse.set_enabled(aux.read('IN1'))
  end
end

var driver = MyDriver()
evse.add_driver(driver)
```

## `board_config` module

Use with `import board_config`. This module providing values from `board.cfg`.

| Function | Description |
|---|---|
| board_config.read | Read config map |

| Config map property | Description |
|---|---|
| device_name | Name of the device (string) |
| proximity | Has PP detection (bool) |
| max_charging_current | Maximum charging current (int)  |
| socket_lock | Has socket lock (bool) |
| rcm | Has residual current monitor (bool) |
| energy_meter | Energy meter (int), possible values `board_config.ENERGY_METER_NONE`, `board_config.ENERGY_METER_CUR`,  `board_config.ENERGY_METER_CUR_VLT` |
| energy_meter_three_phases | Is energy meter three phases (bool)  |
| serial_1 | Type of serial 1 (int), possible values `board_config.SERIAL_NONE`, `board_config.SERIAL_UART`, `board_config.SERIAL_RS485` |
| serial_2 | Type of serial 2 (int), possible values as `serial_1` |
| serial_3 | Type of serial 2 (int), possible values as `serial_1` |
| onewire | Has onewire bus (bool) |
| onewire_temp_sensor | Has temperature sensor on onewire (bool) |

## `aux` module

Use with `import aux`. This module providing access to AUX.

| Function | Description |
|---|---|
| aux.write | Set digital output (string)(bool) |
| aux.read | Get digital input (string)(bool) |
| aux.analog_read | Get analog input (string)(real) |

## `mqtt_client` module

Use with `import mqtt_client`. Module provide `mqtt_client` class with properties

* `init`: constructor with signature`(uri: string [, user: string] [, password: string]])`
* `deinit`: desctructor
* `connect`: method with signature `(on_connect: closure)`
* `connected`: boolean property
* `publish`: method with signature `(topic: string, data: string [, qos: number = 1] [, retry: number = 0]])`
* `set_on_message`: method with signature `(on_message: closure)`
* `subscribe`: method with signature `(topic: string [, qos: number = 1])`
