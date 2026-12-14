| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.31 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±1.7 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.68 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.34 | ±0.5 % |
| DictionaryFilter | hardwoodRowLtWide | 10.7 | ±1.2 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.0 % |
| OneBrc | hardwoodColumnSplits | 83.8 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.5 | ±0.4 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.02 | ±0.8 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.13 | ±0.4 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.8 | ±1.4 % |
| MixedRead | hardwoodRowIdCity | 8.61 | ±0.6 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.20 | ±0.4 % |
| MixedRead | hardwoodRowIdTags | 37.6 | ±0.4 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 | ±0.6 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 111 | ±0.2 % |
| NestedScan | hardwoodRowReaderTyped | 112 | ±0.8 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 553 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.6 | ±0.3 % |
| FlatScan | hardwoodColumnar | 59.4 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 88.6 | ±1.6 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.0 | ±0.5 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.0 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 16,804 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 4.61 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.3 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 55.8 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.14 | ±0.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.8 | ±1.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.2 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maina8cec26-SNAPSHOT ms | 1.1.0-maina8cec26-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 269 | ±0.5 % |
| S3Scan | hardwoodLargeBloomLookup | 85.1 | ±0.3 % |
| S3Scan | hardwoodMultiFileScan | 180 | ±1.8 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.5 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 | ±1.3 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.4 % |
