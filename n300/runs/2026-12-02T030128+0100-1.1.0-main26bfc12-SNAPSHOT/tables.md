| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.6 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 5.01 | ±5.9 % |
| Filter | hardwoodRowReader[matchAll] | 38.6 | ±0.4 % |
| Filter | hardwoodRowReader[selective] | 6.04 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.402 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.8 | ±1.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 9.78 | ±2.1 % |
| DictionaryFilter | hardwoodRowLtWide | 42.6 | ±2.4 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,306 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 216 | ±0.8 % |
| BinaryScan | hardwoodRowStrings | 1,004 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 53.0 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 45.4 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 159 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,637 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 138 | ±1.3 % |
| FlatScan | hardwoodColumnar | 267 | ±0.9 % |
| FlatScan | hardwoodRowReaderIndexed | 438 | ±3.3 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 94.5 | ±1.9 % |
| NarrowScan | hardwoodRowReaderIndexed | 171 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 349 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 19.5 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 101 | ±1.2 % |
| Write | hardwoodRow[ZSTD] | 280 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.6 | ±1.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 | ±1.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 108 | ±2.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 202 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 307 | ±1.7 % |
| S3Scan | hardwoodLargeBloomLookup | 111 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 474 | ±2.9 % |
| S3Scan | hardwoodProjectedScan | 174 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 246 | ±2.7 % |
| S3Scan | hardwoodWideFilteredScan | 312 | ±1.1 % |
