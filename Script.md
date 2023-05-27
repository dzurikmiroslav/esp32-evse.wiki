Script capability allows custom functionality of controller, is based on [Berry scripting language](https://berry-lang.github.io/).

Script settings are in web interface, when you can enable/disable script VM and edit script content. Script content is loaded on controller startup, after enabling or click on reload button. Content is executed once, when you need continuously executing functionality there are drivers.

In addition to the standard Berry functionality, there is API for controlling evse.

## `evse` module

Use with `import evse`.

Root level module, for controlling charging controller.

| Function | Description |
|---|---|
| evse.state | |
| evse.enabled | |
| evse.set_enabled | |
| evse.charging_current | |
| evse.set_charging_current | |
| evse.power | |
| evse.charging_time | |
| evse.consumption | |
| evse.voltage | |
| evse.voltage | |
| evse.voltage | |
| evse.voltage | |
| evse.voltage | |

```berry
import evse
import aux


class MyDriver
  def every_1s()
    
    evse.log(aux.read('IN1'))
  end
end

var d = MyDriver()

evse.add_driver(d)
```