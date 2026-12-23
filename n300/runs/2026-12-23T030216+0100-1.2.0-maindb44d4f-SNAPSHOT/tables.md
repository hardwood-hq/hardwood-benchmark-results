| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.64 | ±1.7 % |
| Filter | hardwoodRowReader[matchAll] | 37.0 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.09 | ±0.6 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.398 | ±0.5 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 | ±1.6 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 | ±0.5 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.7 % |
| DictionaryFilter | hardwoodRowLtWide | 42.3 | ±0.7 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,316 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 490 | ±0.8 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 216 | ±0.1 % |
| BinaryScan | hardwoodRowStrings | 1,000 | ±0.6 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.3 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 44.8 | ±0.4 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.1 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.6 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 25.7 | ±1.8 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.7 | ±1.4 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.6 | ±0.3 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 375 | ±1.7 % |
| NestedScan | hardwoodRowReaderTyped | 394 | ±0.2 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,489 | ±0.3 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 131 | ±1.3 % |
| FlatScan | hardwoodColumnar | 255 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 380 | ±0.2 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 95.0 | ±1.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 170 | ±0.8 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 354 | ±0.8 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 19.7 | ±0.1 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 260 | ±0.8 % |
| Write | hardwoodColumnar[ZSTD] | 96.1 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 232 | ±0.7 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.9 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.0 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.6 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 | ±0.2 % |
| Benchmark | Contender | 1.2.0-maindb44d4f-SNAPSHOT ms | 1.2.0-maindb44d4f-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 310 | ±0.9 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±1.7 % |
| S3Scan | hardwoodMultiFileScan | 528 | ±8.6 % |
| S3Scan | hardwoodProjectedScan | 174 | ±1.1 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 247 | ±7.7 % |
| S3Scan | hardwoodWideFilteredScan | 307 | ±0.4 % |
