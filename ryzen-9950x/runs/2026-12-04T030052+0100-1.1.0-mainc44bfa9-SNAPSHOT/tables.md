| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.89 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±0.6 % |
| Filter | hardwoodRowReader[matchAll] | 8.20 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.32 | ±1.0 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.100 | ±0.6 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.30 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.67 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.36 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 279 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.5 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.4 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.8 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 41.5 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 525 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.3 | ±0.5 % |
| FlatScan | hardwoodColumnar | 58.8 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 87.6 | ±0.8 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.0 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 101 | ±1.8 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.83 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 4.54 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.4 | ±0.4 % |
| Write | hardwoodRow[ZSTD] | 55.6 | ±0.6 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.17 | ±0.7 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.7 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainc44bfa9-SNAPSHOT ms | 1.1.0-mainc44bfa9-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 84.9 | ±0.6 % |
| S3Scan | hardwoodMultiFileScan | 182 | ±1.1 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.0 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 | ±0.9 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.1 % |
