| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 4.67 | ±1.8 % |
| Filter | hardwoodRowReader[matchAll] | 36.4 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 6.09 | ±0.6 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.400 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 | ±0.9 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.2 | ±0.8 % |
| DictionaryFilter | hardwoodRowLtWide | 43.6 | ±1.7 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,324 | ±1.8 % |
| OneBrc | hardwoodColumnSplits | 491 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 217 | ±1.5 % |
| BinaryScan | hardwoodRowStrings | 1,010 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 52.1 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 45.1 (not settled) | ±0.4 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 | ±0.7 % |
| MixedRead | hardwoodColumnIdTags | 25.3 | ±0.7 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.4 | ±1.0 % |
| MixedRead | hardwoodRowIdCity | 39.8 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 | ±0.4 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.3 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.1 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 433 | ±0.9 % |
| NestedScan | hardwoodRowReaderTyped | 448 | ±0.8 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,882 | ±0.9 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 144 | ±2.8 % |
| FlatScan | hardwoodColumnar | 269 | ±1.7 % |
| FlatScan | hardwoodRowReaderIndexed | 431 | ±2.1 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 95.0 | ±2.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 170 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 65,933 | ±1.8 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 101 | ±1.5 % |
| Write | hardwoodRow[ZSTD] | 280 | ±1.4 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.0 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 100.0 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 197 | ±0.8 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 307 | ±2.0 % |
| S3Scan | hardwoodLargeBloomLookup | 113 (not settled) | ±2.3 % |
| S3Scan | hardwoodMultiFileScan | 471 | ±5.3 % |
| S3Scan | hardwoodProjectedScan | 175 | ±1.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 237 (not settled) | ±1.1 % |
| S3Scan | hardwoodWideFilteredScan | 309 | ±0.8 % |
