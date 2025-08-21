## Content

### Basic commands
* [AT](#at) Attention
* [ATE](#ate) Echo mode
* [AT+CMD](#atcmd) AT commands
  
### System commands
* [AT+RST](#atrst) Reboot device
* [AT+CHIP](#atchip) Chip info
* [AT+HEAP](#atheap) Memory heap 

## Basic commands

### AT

This command is used to check that the communication is working properly.

| Command | Return Value | Return Code |
| ------- | ------------ | ----------- |
| AT      | -            | `OK`        |

### ATE

This command is used to see the AT command input on the Serial Terminal.

| Command     | Return Value | Return Code |
| ----------- | ------------ | ----------- |
| ATE`<echo>` | -            | `OK`        |

| Parameter | Type  | Description |
| --------- | ----- | ----------- |
| `<echo>`  | uint8 | `0` or `1`  |

### AT+CMD

This command is used to print all AT commands

| Command | Return Value       | Return Code |
| ------- | ------------------ | ----------- |
| AT+CMD  | *List of commands* | `OK`        |

Example:

```
AT+CMD

ATE0

ATE1

AT+RST

AT+CHIP?
AT+CHIP=?

AT+HEAP?
AT+HEAP=?

...

OK
```

## System commands

### AT+RST

This command is used to reboot device

| Command  | Return Value | Return Code |
| -------- | ------------ | ----------- |
| `AT+RST` | -            | `OK`        |

### AT+CHIP

This command is used to get ESP32 chip model info

| Command     | Return Value                       | Return Code |
| ----------- | ---------------------------------- | ----------- |
| `AT+CHIP?`  | `+CHIP=<model>,<cores>,<revision>` | `OK`        |
| `AT+CHIP=?` | *Command description*              | `OK`        |

| Parameter    | Type   | Description                                                                                   |
| ------------ | ------ | --------------------------------------------------------------------------------------------- |
| `<model>`    | string | Name of model                                                                                 |
| `<cores>`    | uint8  | Number of CPU cores                                                                           |
| `<revision>` | uint16 | Chip revision number (in format MXX; where M - wafer major version, XX - wafer minor version) |

Example:
```
AT+CHIP?

+CHIP="esp32",2,100

OK
```

### AT+HEAP

This command is used to get mempry heap status

| Command     | Return Value           | Return Code |
| ----------- | ---------------------- | ----------- |
| `AT+HEAP?`  | `+HEAP=<used>,<total>` | `OK`        |
| `AT+HEAP=?` | *Command description*  | `OK`        |

| Parameter | Type   | Description              |
| --------- | ------ | ------------------------ |
| `<used>`  | uint32 | Used heap size in bytes  |
| `<total>` | uint32 | Total heap size in bytes |

Example:
```
AT+HEAP?

+HEAP=115992,308884

OK
```
