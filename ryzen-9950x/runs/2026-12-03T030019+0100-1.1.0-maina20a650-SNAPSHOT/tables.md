| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.20 | ±2.6 % |
| Filter | hardwoodRowReader[matchAll] | 8.17 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±1.4 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.6 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.41 | ±0.4 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.75 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.39 | ±0.6 % |
| DictionaryFilter | hardwoodRowLtWide | 10.9 | ±3.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 278 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 83.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.7 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±1.7 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.6 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 40.1 | ±1.3 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 521 | ±0.7 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.2 | ±0.2 % |
| FlatScan | hardwoodColumnar | 58.4 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 90.1 | ±2.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.1 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.1 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 101 | ±2.2 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.89 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 4.58 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 55.6 | ±1.7 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 | ±1.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 | ±0.9 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.4 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.3 % |
| S3Scan | hardwoodMultiFileScan | 179 | ±0.7 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 122 | ±2.8 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.1 % |
