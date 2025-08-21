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

This command is used to read ESP32 chip model info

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

This command is used to read mempry heap status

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

### AT+VER

This command is used to read esp32-evse version

| Command    | Return Value          | Return Code |
| ---------- | --------------------- | ----------- |
| `AT+VER?`  | `+VER=<version>`      | `OK`        |
| `AT+VER=?` | *Command description* | `OK`        |

| Parameter   | Type   | Description                                    |
| ----------- | ------ | ---------------------------------------------- |
| `<version>` | string | Version, commonly in format major.minor.bugfix |

Example:
```
AT+VER?

+VER="1.3.2"

OK
```

### AT+IDFVER

This command is used to read ESP-IDF version

| Command       | Return Value          | Return Code |
| ------------- | --------------------- | ----------- |
| `AT+IDFVER?`  | `+IDFVER=<version>`   | `OK`        |
| `AT+IDFVER=?` | *Command description* | `OK`        |

| Parameter   | Type   | Description     |
| ----------- | ------ | --------------- |
| `<version>` | string | ESP-IDF version |

Example:
```
AT+IDFVER?

+IDFVER="v5.5"

OK
```

### AT+BUILDTIME

This command is used to read datetime of build

| Command          | Return Value               | Return Code |
| ---------------- | -------------------------- | ----------- |
| `AT+BUILDTIME?`  | `+BUILDTIME=<date>,<time>` | `OK`        |
| `AT+BUILDTIME=?` | *Command description*      | `OK`        |

| Parameter | Type   | Description  |
| --------- | ------ | ------------ |
| `<date>`  | string | Compile date |
| `<time>`  | string | Compile time |

Example:
```
AT+BUILDTIME?

+BUILDTIME="Aug 20 2025","22:13:07"

OK
```

### AT+TEMP

This command is used to read measured temperature

| Command     | Return Value                 | Return Code |
| ----------- | ---------------------------- | ----------- |
| `AT+TEMP?`  | `+TEMP=<count>,<high>,<low>` | `OK`        |
| `AT+TEMP=?` | *Command description*        | `OK`        |

| Parameter | Type  | Description                    |
| --------- | ----- | ------------------------------ |
| `<count>` | uint8 | Count of temperature sensors   |
| `<high>`  | int32 | Higest temperature in dg.C*100 |
| `<low>`   | int32 | Lowest temperature in dg.C*100 |

Example:
```
AT+TEMP?

+TEMP=2,2965,2887

OK
```

```
AT+TEMP?

+TEMP=1,2875,2875

OK
```

```
AT+TEMP?

+TEMP=0,0,0

OK
```

## EVSE commands

### AT+STATE

This command is used to read evse state

| Command      | Return Value          | Return Code |
| ------------ | --------------------- | ----------- |
| `AT+STATE?`  | `+STATE=<state>`      | `OK`        |
| `AT+STATE=?` | *Command description* | `OK`        |

| Parameter | Type  | Description                                                                             |
| --------- | ----- | --------------------------------------------------------------------------------------- |
| `<state>` | uint8 | EVSE state number (A=`0`, B1=`1`, B2=`2`, C1=`3`, C2=`4`, D1=`5`, D2=`6`, E=`7`, F=`8`) |

Example:
```
AT+STATE?

+STATE=4

OK
```

### AT+STATE

This command is used to read/write evse charging enabled

| Command              | Return Value          | Return Code |
| -------------------- | --------------------- | ----------- |
| `AT+ENABLE?`         | `+ENABLE=<enable>`    | `OK`        |
| `AT+ENABLE=<enable>` | -                     | `OK`        |
| `AT+ENABLE=?`        | *Command description* | `OK`        |


| Parameter  | Type  | Description |
| ---------- | ----- | ----------- |
| `<enable>` | uint8 | `0` or `1`  |

Example:
```
AT+ENABLE?

+ENABLE=0

OK
```

```
AT+ENABLE=1

OK
```