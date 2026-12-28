| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.74 | ±1.4 % |
| Filter | hardwoodRowReader[matchAll] | 37.4 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.11 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.402 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±1.0 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.1 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 126 | ±7.1 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 42.5 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,308 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 997 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 49.2 | ±2.0 % |
| NullableScan | hardwoodColumns[50] | 44.9 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.3 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 18.9 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 25.6 | ±0.9 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.5 | ±0.3 % |
| MixedRead | hardwoodRowIdCity | 41.4 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 37.0 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.5 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 374 | ±0.4 % |
| NestedScan | hardwoodRowReaderTyped | 335 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,507 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 134 | ±0.6 % |
| FlatScan | hardwoodColumnar | 255 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 383 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 94.6 | ±1.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 173 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 366 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 253 | ±0.5 % |
| Write | hardwoodColumnar[ZSTD] | 95.1 | ±0.6 % |
| Write | hardwoodRow[ZSTD] | 224 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.2 | ±1.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.0 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 184 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 287 | ±0.0 % |
| S3Scan | hardwoodLargeBloomLookup | 95.7 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 361 | ±2.1 % |
| S3Scan | hardwoodProjectedScan | 155 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 192 | ±2.7 % |
| S3Scan | hardwoodWideFilteredScan | 273 | ±0.1 % |
