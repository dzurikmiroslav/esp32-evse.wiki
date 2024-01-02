Script capability allows custom functionality of controller, is based on [Lua](https://lua.org/).

Script settings are in web interface, when you can enable/disable this feature and browsing print messages. 
In Files web interface, you can edit Lua sources. At startup file `/data/init.lua` will be executed.
Lua sources also can be edited through WebDAV, just open in file browser url: `dav://<IP>/dav/data/`. I recommended this way, because you can use favorite Lua IDE...

In addition to the standard Lua functionality, there is additional modules for controlling charging controller:
* evse
* boardconfig
* aux
* json
* mqtt

## `evse` module

Root level module, for controlling charging controller. Globally loaded, not need require this module.

| Constant                    | Value  | Description              |
|-----------------------------|--------|--------------------------|
| evse.STATEA                 | 0      | State A                  |
| evse.STATEB1                | 1      | State B1                 |
| evse.STATEB2                | 2      | State B2                 |
| evse.STATEC1                | 3      | State C1                 |
| evse.STATEC2                | 4      | State C2                 |
| evse.STATED1                | 5      | State D1                 |
| evse.STATED2                | 6      | State D2                 |
| evse.STATEE                 | 7      | State E                  |
| evse.STATEF                 | 8      | State F                  |
| evse.ERRPILOTFAULTBIT       | 1 << 0 | Error pilot_fault        |
| evse.ERRDIODESHORTBIT       | 1 << 1 | Error diode_short        |
| evse.ERRLOCKFAULTBIT        | 1 << 2 | Error lock_fault         |
| evse.ERRUNLOCKFAULTBIT      | 1 << 3 | Error unlock_fault       |
| evse.ERRRCMTRIGGEREDBIT     | 1 << 4 | Error rcm_triggered      |
| evse.ERRRCMSELFTESTFAULTBIT | 1 << 5 | Error rcm_selftest_fault |
| evse.ERRTEMPERATUREHIGHBIT  | 1 << 6 | Error temperature_high   |
| evse.ERRTEMPERATUREFAULTBIT | 1 << 7 | Error temperature_fault  |

| Function                | Description                                                 |
|-------------------------|-------------------------------------------------------------|
| evse.getstate           | Get state (number), possible values `evse.STATE...`         |
| evse.geterror           | Get error bits (number), possible values `evse.ERR...` bits |
| evse.getenabled         | Get charging enabled (bool)                                 |
| evse.setenabled         | Set charging enabled (bool)                                 |
| evse.getavailable       | Get controller available (bool)                             |
| evse.setavailable       | Set controller available (bool)                             |
| evse.getchargingcurrent | Get charging current in A*10 (int)                          |
| evse.setchargingcurrent | Set charging current in A*10 (int)                          |
| evse.getpower           | Get charging power in W (int)                               |
| evse.getchargingtime    | Get charging time in s (int)                                |
| evse.getsessiontime     | Get session time in s (int)                                 |
| evse.getconsumption     | Get consumption in Wh (int)                                 |
| evse.getvoltage         | Get voltages in V (number, number, number)                  |
| evse.getcurrent         | Get current in A (number, number, number)                   |
| evse.getlowtemperature  | Get low temperature (number)                                |
| evse.gethightemperature | Get high temperature (number)                               |
| evse.adddriver          | Add driver (driver table)                                   |

### Driver
Driver is table instance which has predefined event methods:
* loop: called every script task loop, approx 50ms
* every100ms: called every 100ms
* every250ms: called every 250ms
* every1s: called every second

Example:
```lua
local mydriver = {
  every1s = function()
    evse.setenabled(aux.read("IN1"))
  end
}

evse.adddriver(mydriver)
```

## `boardconfig` module
This module providing values from `board.cfg`. Not globally loaded, need require this module.

| Constant                      | Description                      |
|-------------------------------|----------------------------------|
| boardconfig.ENERGYMETERNONE   | Energy meter none                |
| boardconfig.ENERGYMETERCUR    | Energy meter current             |
| boardconfig.ENERGYMETERCURVLT | Energy meter current and voltage |
| boardconfig.SERIALNONE        | Serial none                      |
| boardconfig.SERIALUART        | Serial UART                      |
| boardconfig.SERIALRS485       | Serial RS485                     |

| Value                              | Description                                                      |
|------------------------------------|------------------------------------------------------------------|
| boardconfig.devicename             | Name of the device (string)                                      |
| boardconfig.proximity              | Has PP detection (bool)                                          |
| boardconfig.socketlock             | Has socket lock (bool)                                           |
| boardconfig.rcm                    | Has residual current monitor (bool)                              |
| boardconfig.energymeter            | Energy meter (int), possible values `boardconfig.ENERGYMETER...` |
| boardconfig.energymeterthreephases | Is energy meter three phases (bool)                              |
| boardconfig.serial1                | Type of serial 1 (int), possible values `boardconfig.SERIAL...`  |
| boardconfig.serial2                | Type of serial 2 (int), possible values `boardconfig.SERIAL...`  |
| boardconfig.serial3                | Type of serial 3 (int), possible values `boardconfig.SERIAL...`  |
| boardconfig.onewire                | Has onewire bus (bool)                                           |
| boardconfig.onewiretempsensor      | Has temperature sensor on onewire (bool)                         |
| boardconfig.auxin                  | AUX digital input names (string array)                           |
| boardconfig.auxout                 | AUX digital output names (string array)                          |
| boardconfig.auxain                 | AUX analog input names (string array)                            |

## `aux` module
This module providing access to AUX. Not globally loaded, need require this module.

| Function       | Description                       |
|----------------|-----------------------------------|
| aux.write      | Set digital output (string)(bool) |
| aux.read       | Get digital input (string)(bool)  |
| aux.analogread | Get analog input (string)(int)    |

## `mqtt` module
This module providing access to MQTT broker. Not globally loaded, need require this module.

| Function                 | Signature                                                                      | Description                |
|--------------------------|--------------------------------------------------------------------------------|----------------------------|
| mqtt.client              | `(uri: string [, user: string] [, password: string]]):table`                   | Create mqtt client         |
| mqtt.client:setonconnect | `(cb:function):nil`                                                            | Set on connect handler     |
| mqtt.client:setonmessage | `(cb:function):nil`                                                            | Set on message handler     |
| mqtt.client:connect      | `():nil`                                                                       | Connects to the broker     |
| mqtt.client:disconnect   | `():nil`                                                                       | Disconnect from the broker |
| mqtt.client:subscribe    | `(topic: string [, qos: number = 1]):nil`                                      | Subscribe to topic         |
| mqtt.client:unsubscribe  | `(topic: string):nil`                                                          | Unsubscribe from topic     |
| mqtt.client:publish      | `(topic: string, data: string [, qos: number = 1] [, retry: number = 0]]):nil` | Publish message            |

