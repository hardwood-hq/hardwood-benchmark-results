| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.85 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.5 % |
| Filter | hardwoodRowReader[matchAll] | 8.19 | ±0.3 % |
| Filter | hardwoodRowReader[selective] | 1.26 | ±0.1 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±1.3 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.26 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.1 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.21 | ±1.2 % |
| DictionaryFilter | hardwoodRowLtWide | 10.7 | ±0.4 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.2 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.6 % |
| BinaryScan | hardwoodRowStrings | 223 | ±0.3 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±0.9 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.96 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.45 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 6.10 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 | ±1.6 % |
| MixedRead | hardwoodRowIdCity | 8.56 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 37.4 | ±0.3 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 | ±1.1 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 98.5 | ±0.7 % |
| NestedScan | hardwoodRowReaderTyped | 101 | ±1.4 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 497 | ±0.5 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 29.7 | ±0.7 % |
| FlatScan | hardwoodColumnar | 54.6 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 86.3 | ±2.3 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.2 | ±0.2 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 102 | ±1.9 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.55 | ±0.6 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.4 | ±0.7 % |
| Write | hardwoodColumnar[ZSTD] | 20.1 | ±0.4 % |
| Write | hardwoodRow[ZSTD] | 53.7 | ±0.8 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.2 | ±1.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.0 | ±0.8 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.4 % |
| S3Scan | hardwoodMultiFileScan | 181 | ±0.9 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±1.4 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.7 % |
