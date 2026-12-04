| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.7 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.92 | ±1.1 % |
| Filter | hardwoodRowReader[matchAll] | 36.3 | ±0.4 % |
| Filter | hardwoodRowReader[selective] | 6.12 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.402 | ±1.1 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.1 | ±0.8 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.7 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 42.5 | ±1.7 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,314 | ±1.7 % |
| OneBrc | hardwoodColumnSplits | 494 | ±0.1 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 214 | ±0.7 % |
| BinaryScan | hardwoodRowStrings | 1,011 | ±1.4 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 53.2 (bimodal) | ±5.0 % |
| NullableScan | hardwoodColumns[50] | 45.3 (not settled) | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 160 | ±1.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,707 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 139 | ±1.3 % |
| FlatScan | hardwoodColumnar | 268 | ±0.2 % |
| FlatScan | hardwoodRowReaderIndexed | 419 | ±0.6 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 93.7 | ±2.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 170 | ±0.8 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 346 | ±1.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.3 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 101 | ±1.7 % |
| Write | hardwoodRow[ZSTD] | 279 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.5 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.6 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 | ±0.8 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 307 | ±0.8 % |
| S3Scan | hardwoodLargeBloomLookup | 113 | ±1.3 % |
| S3Scan | hardwoodMultiFileScan | 521 | ±7.6 % |
| S3Scan | hardwoodProjectedScan | 174 | ±0.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 244 | ±1.9 % |
| S3Scan | hardwoodWideFilteredScan | 308 | ±0.7 % |
