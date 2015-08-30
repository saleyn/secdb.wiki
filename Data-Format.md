## SecDB Data Format ##

Note: the format described below is for the new release but not currently implemented!

### Data Types ###
| Type     | Description                                                             |
| -------- | ----------------------------------------------------------------------- |
| byte     | unsigned 8-bit integer                                                  |
| int16    | signed 16-bit integer                                                   |
| uint16   | unsigned 16-bit integer                                                 |
| int32    | signed 32-bit integer                                                   |
| uint32   | unsigned 32-bit integer                                                 |
| int64    | signed 64-bit integer                                                   |
| uint64   | unsigned 64-bit integer                                                 |
| double   | floating point 64-bit number                                            |
| leb128   | [little endian base 128](https://en.wikipedia.org/wiki/LEB128)          |
| uleb128  | [unsigned little endian base 128](https://en.wikipedia.org/wiki/LEB128) |
| datetime | number of microseconds since UNIX epoch (1970-01-01 00:00:00)           |
| string   | string coded as size (uleb128) followed by UTF8 bytes                   |

### File Structure ###
```
File Header
Streams Metadata
Candle Metadata  (e.g. 1H candles)
Candle Data
...
Data
```
### File Header ###
```
#!/usr/bin/env secdb
version:     2
date:        2012-01-15
depth:       2
px-step:     0.05
exchange:    KRX
symbol:      KPI
instr:       #KOS
secid:       1234
```
### Streams Metadata ###
| ColumnName  | Type   | Description          |
| ----------- | ------ | -------------------- |
| Header      | byte   | 0x1 - Streams header |
| StreamCount | byte   | Number of streams    |
| DataOffset  | uint32 | Offset to data       |
| StreamMeta  | struct | Stream Meatadata     |

### Stream Metadata ###
| ColumnName | Type   | Description         |
| ---------- | ------ | ------------------- |
| Header     | byte   | 0x2 - Stream header |
| StreamID   | byte   | 1 - quote           |
|            |        | 2 - order           |
|            |        | 3 - trade           |
|            |        | 4 - volume          |
|            |        | 5 - message         |

### Candle Metadata ###
| ColumnName  | Type   | Description                 |
| ----------- | ------ | --------------------------- |
| Header      | byte   | 0x3 - Candle header         |
| Filler      | byte   |                             |
| CandleSize  | uint16 | Size of a candle in seconds |
| StartTime   | uint32 | Offset (sec) since midnight |
| CandleCount | uint32 | Total number of candles     |
| CandleData  | struct | Candle Data                 |

### Candle Data ###
| ColumnName | Type   | Description                 |
| ---------- | ------ | --------------------------- |
| Open       | int32  | Open price in price steps   |
| High       | int32  | High price in price steps   |
| Low        | int32  | Low price in price steps    |
| Close      | int32  | Close price in price steps  |
| BuyVolume  | int32  | Total buy volume            |
| SellVolume | int32  | Total sell volume           |

