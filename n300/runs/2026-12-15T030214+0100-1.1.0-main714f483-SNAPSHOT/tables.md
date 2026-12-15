| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.62 | ±2.9 % |
| Filter | hardwoodRowReader[matchAll] | 36.5 | ±0.5 % |
| Filter | hardwoodRowReader[selective] | 6.03 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.397 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±1.5 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.7 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.2 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 43.3 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,308 (not settled) | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 491 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±0.8 % |
| BinaryScan | hardwoodRowStrings | 1,008 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 52.2 | ±0.6 % |
| NullableScan | hardwoodColumns[50] | 45.1 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 (not settled) | ±0.6 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 25.1 | ±1.6 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.6 | ±0.2 % |
| MixedRead | hardwoodRowIdCity | 39.8 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.3 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 426 | ±1.2 % |
| NestedScan | hardwoodRowReaderTyped | 436 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,695 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 137 | ±1.6 % |
| FlatScan | hardwoodColumnar | 266 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 428 | ±2.7 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 92.6 | ±1.7 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 351 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 272 (not settled) | ±3.5 % |
| Write | hardwoodColumnar[ZSTD] | 102 | ±0.9 % |
| Write | hardwoodRow[ZSTD] | 279 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.2 | ±2.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.7 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.0 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 194 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 314 | ±0.8 % |
| S3Scan | hardwoodLargeBloomLookup | 110 | ±0.8 % |
| S3Scan | hardwoodMultiFileScan | 502 (bimodal) | ±11.2 % |
| S3Scan | hardwoodProjectedScan | 176 | ±0.8 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 245 | ±3.7 % |
| S3Scan | hardwoodWideFilteredScan | 309 | ±1.6 % |
