## SecDB Data Format ##

Note: the format described below is for the new release but not currently implemented!

SecDB files are stored in the file system using the following naming convention:

```
ROOT_DIR   - variable holding the root of the SecDB directory tree

${ROOT_DIR}/EXCHANGE/SYMBOL/YYYY/MM/YYYYMMDD.INSTRUMENT.sdb

where:
    EXCHANGE    - the name of the exchange (e.g. "KRX")
    SYMBOL      - the company-specific symbol name of the given security (e.g. "KR4101")
    YYYY        - market data year (e.g. "2015")
    MM          - market data month in range 1..12 (e.g. "05")
    INSTRUMENT  - exchange-specific instrument name (e.g. "KR4101K60008")
```

## TODO ##
Add PxLevels.Count

### Data Types ###
Note: SecDB uses [Little Endian](https://en.wikipedia.org/wiki/Endianness#Little-endian)
format for serialization.

| Type     | Description                                                                |
| -------- | -------------------------------------------------------------------------- |
| byte     | unsigned 8-bit integer                                                     |
| int16    | signed 16-bit integer                                                      |
| uint16   | unsigned 16-bit integer                                                    |
| int32    | signed 32-bit integer                                                      |
| uint32   | unsigned 32-bit integer                                                    |
| int64    | signed 64-bit integer                                                      |
| uint64   | unsigned 64-bit integer                                                    |
| double   | floating point 64-bit number                                               |
| leb128   | [little endian base 128](https://en.wikipedia.org/wiki/LEB128)             |
| uleb128  | [unsigned little endian base 128](https://en.wikipedia.org/wiki/LEB128)    |
| midsecs  | leb128 seconds since midnight of the current date of this file (UTC)       |
| datetime | uint64 - microseconds since UNIX epoch (1970-01-01 00:00:00 UTC)           |
| difftime | uleb128 - number of microseconds since last difftime or second stamp       |
| string   | string (uleb128 size followed by UTF8 bytes with 128k size limit)          |

### File Structure ###
* File is specific to one instrument/symbol
* The number of streams is predefined at the time of file creation

```
+---------------------------------+
| File Header                     |
+---------------------------------+
| StreamsMeta - Streams Metadata  | ---- Has data offset pointing to ---+
|+-------------------------------+|      the beginning of streamed data |
||StreamMeta[1]                  ||                                     v
|| ...                           ||                                     |
||StreamMeta[S]                  ||                                     |
|+-------------------------------+|                                     |
+---------------------------------+                                     |
| CandlesMeta - Candles Metadata  |                                     |
|+-------------------------------+|                                     v
||CandleHeader[1] (e.g. 1m bars) || -- Offset to candle data --+        |
|| ...                           ||                            |        |
||CandleHeader[N] (e.g. 1h bars) || ----+                      v        |
|+-------------------------------+|     |                      |        |
+---------------------------------+     v                      |        |
|+-------------------------------+|     |                      |        |
||Candle[1]                      || <---|----------<-----------+        v
||Candle[M]                      ||     v                               |
|+-------------------------------+|     |                               |
||Candle[1]                      || <---+                               |
||Candle[K]                      ||                                     v
|+-------------------------------+|                                     |
+---------------------------------+                                     |
| Beginning of Stream Data Marker | <--------------<--------------------+
+---------------------------------+
|                                 |
| Stream Data                     |
|                                 |
+---------------------------------+
```

### File Header ###
File Header is stored in ASCII format separated from the rest of the binary data with ``\n\n``.
Required fields are given in the order listed below. The header may contain optional fields
immediately after the required section and before the terminating ``\n\n``.
```bash
#!/usr/bin/env secdb
version:  2
utc-date: 2012-01-15 (+0900 KST)
exchange: KRX
symbol:   KR4101
instr:    KR4101K90008
secid:    1234
px-step:  0.05
depth:    3
uuid:     a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11
```
| Field    | Format                | Req | Description                     |
| -------- | --------------------- | --- | ------------------------------- |
| version  | Int                   |  Y  | File format version             |
| utc-date | YYYY-MM-DD (+HHMM TZ) |  Y  | UTC date of market data (*)     |
| exchange | String                |  Y  | Exchange producing market data  |
| symbol   | String                |  Y  | Company-assigned security name  |
| instr    | String                |  Y  | Exchange-assigned security name |
| secid    | Inst                  |  Y  | Exchange-assigned security ID   |
| depth    | Int                   |  Y  | Max depth of mkt quotes (1..16) |
| px-step  | Float                 |  Y  | Instrument's min price step     |
| uuid     | String                |  Y  | Company-generated uniq file ID  |
(*) The date corresponds to the beginning of market data hours in UTC. The time zone is
expressed as the `+/-` sign followed by `HHMM` offset and the symbolic acronym of the time zone name.

### StreamsMeta (Streams Metadata) ###
DataOffset is the file offset to the first non-metadata/candle streamed message in the file.

| Column      | Type     | Description                                        |
| ----------- | -------- | -------------------------------------------------- |
| Header      | byte     | 0x1 - Streams header                               |
| Compression | byte     | 0 - None                                           |
|             |          | 1 - gzip                                           |
| DataOffset  | uint32   | Offset to data (*)                                 |
| StreamCount | byte     | Number of streams (excluding mandatory StreamID=0) |
| StreamMetas | struct[] | Array of StreamMeta                                |
(*) - used for validating that the position of data begins immediately
after the end of metadata. Used for file integrity checking.

### StreamMeta (Stream Metadata) ###
| Column      | Type    | Description                                   |
| ----------- | ------  | --------------------------------------------- |
| Header      | byte    | 0x2 - Stream header                           |
| StreamID    | byte    | 0 - Seconds (mandatory stream)                |
|             |         | 1 - Quotes                                    |
|             |         | 2 - Trade                                     |
|             |         | 3 - Order                                     |
|             |         | 4 - Summary                                   |
|             |         | 5 - Info                                      |

### CandlesMeta (Candles Metadata) ###
| Column       | Type     | Description                   |
| ------------ | -------- | ----------------------------- |
| Header       | byte     | 0x3 - Candles metadata header |
| Filler       | byte     |                               |
| HdrCount     | uint16   | Number of candle headers      |
| CandleHdrs   | struct[] | Array of CandleHeader         |

### CandleHeader (Candle Metadata) ###
* Variable bit encoding is not used for candle data
* Candle resolutions have pre-allocated chunk sizes
* Candle data contains offsets in the data segment

| Column      | Type     | Description                         |
| ----------- | -------- | ----------------------------------- |
| Header      | byte     | 0x4 - Candle Block Header           |
| Filler      | byte     |                                     |
| Resolution  | uint16   | Size of a candle in seconds         |
| StartTime   | int32    | Offset (sec) since UTC midnight (1) |
| CandleCount | uint32   | Total number of candles             |
| DataOffset  | uint32   | Offset of candle data in file (2)   |
1. The candles cover a continuous homogeneous time interval beginning with
`StartTime` and lasting for `CandleCount` candle intervals of the given `Resolution`.
2. The offset is specified from the beginning of file.

### Candle (Candle Data) ###
* These samples get repeated `CandleCount` times as specified in the corresponding
`CandleHeader`.

| Column     | Type   | Description                                    |
| ---------- | ------ | ---------------------------------------------- |
| Open       | int32  | Open price in price steps                      |
| High       | int32  | High price in price steps                      |
| Low        | int32  | Low price in price steps                       |
| Close      | int32  | Close price in price steps                     |
| BuyVolume  | int32  | Total buy volume                               |
| SellVolume | int32  | Total sell volume                              |
| Offset     | uint64 | File offset to the first second in this candle |

## Beginning of Stream Data Marker ##
| Column     | Type   | Description                                   |
| ---------- | ------ | --------------------------------------------- |
| MagicConst | uint32 | 0xABBABABA (*)                                |
(*) This constant value signifies beginning of data streams.

## Stream Data ##
Stream Data consists of a header and body.
The header is composed of three fields:
```
+-------+--------+---------+
|IsDelta|StreamID|Timestamp|
+-------+--------+---------+
  1bit     7bits   uleb128
```
* `IsDelta`   - Indicates if the sample contains a metric (e.g. price) that represents
  the delta from the prior sample in the same stream
* `StreamID`  - the stream identifier
* `Timestamp` - in the `Seconds` stream this value is the number of seconds since midnight
(UTC) coded as a signed `leb128` integer. In all other streams this is the number of
microseconds since the second found in the prior `Seconds` sample coded as `uleb128`.

### Seconds Stream ###
This is a mandatory stream designated to record markers of seconds elapsed
since UTC midnight of current file's date.

| Column     | Type      | Description                                  |
| ---------- | --------- | -------------------------------------------- |
| IsDelta    | bit{1}    | Const: 0-Full                                |
| StreamID   | bit{2:7}  | 0x00 - Seconds stream identifier             |
| Timestamp  | midsecs   | (leb128) Current seconds since UTC midnight  |

### Quotes Stream ###
| Column     | Type      | Description                    |
| ---------- | --------- | ------------------------------ |
| IsDelta    | bit{0}    | 0-Full, 1-Delta                |
| StreamID   | bit{1:7}  | 0x01 - Quote stream identifier |
| Timestamp  | difftime  | Current Time                   |
| BidCount   | bit{0:3}  | Count of bids in PxLevel items |
| AskCount   | bit{4:7}  | Count of asks in PxLevel items |
| PxLevels   | struct[]  | Array of PxLevel (*)           |
(*) `PxLevels` array is composed of `BidCount` bids followed by `AskCount` asks
all sorted in the ascending order. The value of the _first_ bid price in the `PxLevels`
array depends on the following rule:

* If this is the first `Quotes` sample being written after the `Second` sample,
  the value of the first price in the `PxLevels` array represents the actual price value
  (in price steps). In this case `IsDelta` is set to `0`.
* For each subsequent `Quotes` sample in the data stream within that `Second`,
  the price value is the incremental difference (in price steps) between the last
  `Quotes` sample's price (the first value in the last processed Quotes.PxLevels array)
  and the first price value in the current Quotes.PxLevels array (in price steps).
  In this case `IsDelta` is set to `1`.

Example (`IsDelta` = 1, `BidCount` = 2, `AskCount` = 2):
```
PxLevels = [{58, 20}, {60, 15},  // Bids, best bid price is 60, level[2] price is 58
            {65, 30}, {67, 45}]  // Asks, best ask price is 65, level[2] price is 67
```
#### PxLevel (Price Level) ####
| Column     | Type     | Description                 |
| ---------- | -------- | --------------------------- |
| Price      | leb128   | Price (in price steps) (*)  |
| Quantity   | leb128   | Bid Qty (>0), Ask Qty (>0)  |
(*) See the note above for the value of the first price in the PxLevels array.
For every subsequent price at position `N` in the Quote array, the value is the
difference between `[N-1]` and `[N]` price values expressed in price steps.

### Trade Stream ###
The FieldMask is a bitmap field that defines presence of corresponding optional fields in the data.
Bits 0...3 are informational, and 4-7 are presence bits.

| Column     | Type     | Description                                                               |
| ---------- | -------- | ------------------------------------------------------------------------- |
| IsDelta    | bit{1}   | 0-Full, 1-Delta                                                           |
| StreamID   | bit{2:7} | 0x02 - Trade stream identifier                                            |
| Timestamp  | difftime | Current Time                                                              |
| FieldMask  | byte     | Hybrid field presence bitmap. Bits:                                       |
|            |          | * 0    - Internal trade (vs external trades by other traders at exchange) |
|            |          | * 1..2 - Agressor (0 - undef, 1 - aggressor, 2 - passive)                 |
|            |          | * 3    - Side (0 - buy, 1 - sell)                                         |
|            |          | * 4    - Set if trade Qty is present                                      |
|            |          | * 5    - Set if TradeID is present                                        |
|            |          | * 6    - Set if OrderID is present                                        |
| Price      | leb128   | Trade price (in price steps) (*)                                          |
| Qty        | leb128   | Trade quantity (optional)                                                 |
| TradeID    | uleb128  | Trade identifier (optional)                                               |
| OrderID    | uleb128  | Order identifier corresponding to this trade (optional)                   |
(*) The encoding of the trade `Price` value is determined by the following rule:

* If this is the first Trade sample being written after the Second sample,
  the `Price` value represents the actual price value (in price steps).
  In this case `IsDelta` is set to `0`.
* For each subsequent `Trade` sample in the data stream within that `Second`,
  the price value is the incremental difference (in price steps) between
  the last `Trade`'s `Price` and the current `Price` price value
  (in price steps).  In this case `IsDelta` is set to `1`.

### Order Stream ###
This message indicates an order-related event

| Column     | Type     | Description                                  |
| ---------- | -------- | -------------------------------------------- |
| IsDelta    | bit{1}   | 0-Full, 1-Delta                              |
| StreamID   | bit{2:7} | 0x03 - Order stream identifier               |
| Timestamp  | difftime | Current Time                                 |
| FieldMask  | byte     | Field presence bitmap. Bits:                 |
|            |          | * 0 - Order is internal (else - external)    |
|            |          | * 1 - Cancel all (no following fields)       |
|            |          | * 2 - Order is active, OrderID,Price,Qty present (else - canceled, only OrderID present)          |
|            |          | * 3 - This is a replacement order (has OrderID,Price,Qty,OrdOrderID) |
|            |          | * 4 - Side (0 - buy, 1 - sell) of active order                       |
|            |          | * 5 - Order is take profit                   |
|            |          | * 6 - This is stop-loss order                |
| OrderID    | leb128   | Order number                                 |
| Price      | leb128   | Order Price (in price steps) (*)             |
| Qty        | leb128   | Order Quantity or remaining quantity         |
| OldOrderID | leb128   | Old OrderID for replacement orders           |
(*) Price encoding follows the same rule as for `Trades.Price`.

### Summary Stream ###
This message contains market data summary information

| Column     | Type     | Description                                         |
| ---------- | -------- | --------------------------------------------------- |
| IsDelta    | bit{1}   | Const: 0-Full                                       |
| StreamID   | bit{2:7} | 0x04 - Summary stream identifier                    |
| Timestamp  | difftime | Current Time                                        |
| FieldMask  | byte     | Field presence bitmap. Bits:                        |
|            |          | * 0 - total bid volume (BidQty)                     |
|            |          | * 1 - total ask volume (AskQty)                     |
|            |          | * 2 - open positions (Positions)                    |
|            |          | * 3 - total risk in base currency (RiskAmt)         |
| BidQty     | uleb128  | Total bid volume (optional)                         |
| AskQty     | uleb128  | Total ask volume (optional)                         |
| Positions  | leb128   | Open positions (< 0 - short, > 0 - long) (optional) |
| RiskAmt    | double   | Total open risk amount (< 0 - profit) (optional)    |

### Info ###
| Column     | Type     | Description                                  |
| ---------- | -------- | -------------------------------------------- |
| IsDelta    | bit{1}   | Const: 0-Full                                |
| StreamID   | bit{2:7} | 0x05 - Order stream identifier               |
| Timestamp  | difftime | Current Time                                 |
| Type       | byte     | Message type:                                |
|            |          | * 0 - string                                 |
|            |          | * 1 - resource identifier                    |
| Body       | string   | Message body (optional: set if Type is 0)    |
| ResID      | uleb128  | Resource ID  (optional: set if Type is 1)    |