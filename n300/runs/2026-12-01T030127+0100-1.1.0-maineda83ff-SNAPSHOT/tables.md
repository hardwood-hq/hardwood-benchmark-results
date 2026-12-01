| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 5.20 | ±1.9 % |
| Filter | hardwoodRowReader[matchAll] | 38.8 | ±0.6 % |
| Filter | hardwoodRowReader[selective] | 6.15 | ±2.6 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.403 | ±0.8 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.7 | ±1.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 42.3 | ±1.9 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,314 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 491 (not settled) | ±0.3 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 217 | ±0.9 % |
| BinaryScan | hardwoodRowStrings | 1,005 | ±1.5 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 53.4 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 45.3 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 163 | ±1.5 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,717 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 138 | ±0.1 % |
| FlatScan | hardwoodColumnar | 267 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 435 | ±2.2 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.6 | ±1.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 172 | ±0.0 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 350 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 102 | ±1.2 % |
| Write | hardwoodRow[ZSTD] | 279 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.2 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 107 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 200 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maineda83ff-SNAPSHOT ms | 1.1.0-maineda83ff-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 308 | ±0.8 % |
| S3Scan | hardwoodLargeBloomLookup | 110 | ±1.6 % |
| S3Scan | hardwoodMultiFileScan | 485 | ±4.8 % |
| S3Scan | hardwoodProjectedScan | 176 | ±1.1 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 257 | ±1.3 % |
| S3Scan | hardwoodWideFilteredScan | 310 | ±0.9 % |
