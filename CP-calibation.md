Control pilot calibration is performed by setting the right `PILOT_DOWN_TRESHOLD_X` values in `board.cfg`.
These values are used for detection EVSE states and diode short error.

Next table descibe J1772 specification pilot states.

| State | High voltage | Low voltage | Frequency | Resistance |
|-------|--------------|-------------|-----------|------------|
| A     | 12 V         | N/A         | N/A       | N/A        |
| B     | 9 V          | -12 V       | 1 kHz     | 2.74 kΩ    |
| C     | 6 V          | - 12V       | 1 kHz     | 882 Ω      |
| D     | 3 V          | - 12V       | 1 kHz     | 246 Ω      |
| E     | 0 V          | 0 V         | N/A       |            |
| F     | N/A          | -12 V       | N/A       |            |

On following example, sensing CP voltage is provided by voltage divider with shift (R2, R4, R6).
Wire `CP_OUT` is connected to the EV, `CP_SENS` is connected to ESP32 adc.

![CP sensing circuit](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/cp-sens-circuit.png)

For this circuit there is simulation with EV side:

**State A**

![CP simulation A](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/cp-sim-a.png)

**State B**

![CP simulation B](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/cp-sim-b.png)

**State C**

![CP simulation C](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/cp-sim-c.png)

**State D**

![CP simulation D](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/cp-sim-d.png)

**And negative voltage**

For diode short detection, just detect -6V in the lower voltage. 

![CP simulation negative](https://github.com/dzurikmiroslav/esp32-evse/wiki/images/cp-sim-neg.png)
