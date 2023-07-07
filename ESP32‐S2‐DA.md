# ESP32-S2 DIY ALPHA

## Pinout

![Pinout](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/esp32s2da-terminals.png)

### Buttons

### Led`s


### Terminals

| Name   | Meaning                                |
|--------|----------------------------------------|
| B      | Detection of the locking actuator      |
| R      | Control of the locking actuator        |
| W      | Control of the locking actuator        |
| CP     | Control Pilot                          |
| PP     | Proximity Plug                         |
| GND    | Ground                                 |
| 12V    | 12V                                    |
| OUT1   | Low side output 1                      |
| OUT2   | Low side output 1                      |
| OUT3   | Low side output 1                      |
| OUT4   | High side output 1                     |
| IN1    | Digital input 1                        |
| IN2    | Digital input 2                        |
| IN3    | Analog input 3                         |
| GND    | Ground                                 |
| DATA   | 1-Wire bus [<sup>1</sup>](#ter1)       |
| 5V     | 5V power supply                        |
| 12V    | 12V power supply                       |
| A+     | RS-485 A+ pin [<sup>2</sup>](#ter2)    |
| B-     | RS-485 B- pin [<sup>2</sup>](#ter2)    |
| UART   | UART serial bus (with 5V power supply) |
| AR_RLY | Relay output for AC contactor          |
| PE     | Protective Earth [<sup>3</sup>](#ter3) |
| N      | Neutral                                |
| L      | Line                                   |
| L1     | L1 voltage sensing                     |
| L2     | L2 voltage sensing                     |
| L3     | L3 voltage sensing                     |
| CT1    | L1 current transformer                 |
| CT2    | L2 current transformer                 |
| CT3    | L3 current transformer                 |
| RCM    | Residual current monitor (RCM14-01)    |

<a id="ter1">1: 1-Wire bus for external temperature sensor DS18B20</a>
<a id="ter2">2: RS-485 bus with 120Ω terminator resistor</a>
<a id="ter3">3: Contected to GND</a>