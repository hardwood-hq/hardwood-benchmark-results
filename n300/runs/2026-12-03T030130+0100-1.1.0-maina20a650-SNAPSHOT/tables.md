| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.7 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 5.41 | ±2.2 % |
| Filter | hardwoodRowReader[matchAll] | 38.7 | ±0.4 % |
| Filter | hardwoodRowReader[selective] | 5.98 | ±0.9 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.407 | ±1.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.6 | ±2.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.6 % |
| DictionaryFilter | hardwoodRowLtWide | 42.7 | ±3.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,314 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 496 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 215 | ±0.9 % |
| BinaryScan | hardwoodRowStrings | 1,000 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 53.1 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 45.4 | ±0.6 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 162 | ±1.3 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,645 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 139 | ±1.2 % |
| FlatScan | hardwoodColumnar | 265 | ±0.3 % |
| FlatScan | hardwoodRowReaderIndexed | 427 | ±2.2 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 93.0 | ±1.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 173 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 349 | ±1.5 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.8 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 102 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 279 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.5 | ±1.0 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 97.7 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maina20a650-SNAPSHOT ms | 1.1.0-maina20a650-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 308 | ±1.7 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±1.9 % |
| S3Scan | hardwoodMultiFileScan | 464 | ±6.5 % |
| S3Scan | hardwoodProjectedScan | 176 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 240 | ±3.3 % |
| S3Scan | hardwoodWideFilteredScan | 311 | ±0.9 % |
