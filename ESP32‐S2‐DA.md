# ESP32-S2 DIY ALPHA

## Desciption

![Pinout](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/esp32s2da-terminals.png)

### Buttons
| Name  | Meaning                                              | Note          |
|-------|------------------------------------------------------|---------------|
| BOOT  | Activate WiFi AP, during restart enter flashing mode | ESP gpio0 pin |
| RESET | Restart controller                                   | ESP en pin    |


### Led`s
| Name | Meaning  | Color | Description                                                                                                                                                                  |
|------|----------|-------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| WIFI | WiFi     | Blue  | off - no WiFi connection <br/> on - connected to WiFi <br/> flashing (on/off 100/900ms) - Started WiFi AP <br/> flashing (on/off 1900/100ms) - WiFi AP has client connection |
| CHR  | Charging | Green | off - no vehicle conected <br/> flashing - vehicle connected but not charging <br/> on - vehicle charging                                                                    |
| ERR  | Error    | Red   | off - no error <br/> on - is in error state                                                                                                                                  |


   

### Terminals

| Name   | Meaning                                | Note                                     |
|--------|----------------------------------------|------------------------------------------|
| B      | Detection of the locking actuator      |                                          |
| R      | Control of the locking actuator        |                                          |
| W      | Control of the locking actuator        |                                          |
| CP     | Control Pilot                          |                                          |
| PP     | Proximity Plug                         |                                          |
| GND    | Ground                                 | System ground                            |
| 12V    | 12V                                    |                                          |
| OUT1   | Low side output 1                      |                                          |
| OUT2   | Low side output 2                      |                                          |
| OUT3   | Low side output 3                      |                                          |
| OUT4   | High side output 1                     |                                          |
| IN1    | Digital input 1                        |                                          |
| IN2    | Digital input 2                        |                                          |
| IN3    | Analog input                           |                                          |
| GND    | Ground                                 | System ground                            |
| DATA   | 1-Wire bus                             | For external temperature sensor DS18B20  |
| 5V     | 5V power supply                        |                                          |
| 12V    | 12V power supply                       |                                          |
| A+     | RS-485 A+ pin                          | RS-485 bus with 120Ω terminator resistor |
| B-     | RS-485 B- pin                          | RS-485 bus with 120Ω terminator resistor |
| UART   | UART serial bus (with 5V power supply) |                                          |
| AR_RLY | Relay output for AC contactor          |                                          |
| PE     | Protective Earth                       | Conetected to system ground              |
| N      | Neutral                                | Neutral conductor, power grid            |
| L      | Line                                   | Phase, power grid                        |
| L1     | L1 voltage input                       |                                          |
| L2     | L2 voltage input                       |                                          |
| L3     | L3 voltage input                       |                                          |
| CT1    | L1 current transformer                 |                                          |
| CT2    | L2 current transformer                 |                                          |
| CT3    | L3 current transformer                 |                                          |
| RCM    | Residual current monitor               | RCM14-01                                 |

## Connection examples

## With socket outlet

![Wiring socket outlet](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/esp32s2da-wiring-lock.png)

## With fixed cable

![Wiring fixed cable](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/esp32s2da-wiring-cable.png)