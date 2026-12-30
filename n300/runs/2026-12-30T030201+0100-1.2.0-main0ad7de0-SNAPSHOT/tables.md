| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.75 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 37.5 | ±0.3 % |
| Filter | hardwoodRowReader[selective] | 6.23 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.400 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 (not settled) | ±0.6 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.3 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 122 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.2 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 42.6 | ±3.5 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,311 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 493 | ±1.3 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 216 | ±0.5 % |
| BinaryScan | hardwoodRowStrings | 987 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.8 | ±0.6 % |
| NullableScan | hardwoodColumns[50] | 44.9 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.2 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.7 % |
| MixedRead | hardwoodColumnIdTags | 25.5 | ±1.5 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.7 | ±1.6 % |
| MixedRead | hardwoodRowIdCity | 41.4 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 37.0 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 374 | ±0.2 % |
| NestedScan | hardwoodRowReaderTyped | 331 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,509 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 131 | ±0.3 % |
| FlatScan | hardwoodColumnar | 256 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 383 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 93.0 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 172 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 363 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 251 | ±0.9 % |
| Write | hardwoodColumnar[ZSTD] | 94.5 | ±0.5 % |
| Write | hardwoodRow[ZSTD] | 224 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.0 | ±0.9 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.0 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 185 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 286 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 95.7 | ±0.8 % |
| S3Scan | hardwoodMultiFileScan | 364 | ±0.6 % |
| S3Scan | hardwoodProjectedScan | 154 | ±0.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 190 (not settled) | ±0.4 % |
| S3Scan | hardwoodWideFilteredScan | 271 | ±0.1 % |
