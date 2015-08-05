## SecDB Data Format ##

Note: the format described below is for the new release but not currently implemented!

### Data Types ###

* byte     - unsigned 8-bit integer
* int16    - signed 16-bit integer
* uint16   - unsigned 16-bit integer
* int32    - signed 32-bit integer
* uint32   - unsigned 32-bit integer
* int64    - signed 64-bit integer
* uint64   - unsigned 64-bit integer
* double   - floating point 64-bit number
* leb128   - [little endian base 128](https://en.wikipedia.org/wiki/LEB128)
* uleb128  - [unsigned little endian base 128](https://en.wikipedia.org/wiki/LEB128)
* datetime - number of microseconds since UNIX epoch (1970-01-01 00:00:00)
* string   - string coded as size (uleb128) followed by UTF8 bytes

### File Header ###
```
#!/usr/bin/env secdb
version:     2
date:        2012-01-15
chunk-size:  300
depth:       2
scale:       100
symbol:      KPI
instr:       #KOS
have-candle: true
px-step:     0.05
```
