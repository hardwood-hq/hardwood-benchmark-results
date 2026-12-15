| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.88 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.2 % |
| Filter | hardwoodRowReader[matchAll] | 8.14 | ±0.6 % |
| Filter | hardwoodRowReader[selective] | 1.32 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.66 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.35 (not settled) | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 10.9 | ±1.6 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.0 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.4 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.02 | ±0.1 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.08 | ±0.4 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.3 (bimodal) | ±4.5 % |
| MixedRead | hardwoodRowIdCity | 8.56 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.24 | ±0.9 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.5 | ±0.0 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 110 | ±0.5 % |
| NestedScan | hardwoodRowReaderTyped | 109 | ±1.9 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 520 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.4 | ±0.3 % |
| FlatScan | hardwoodColumnar | 58.6 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 87.8 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.0 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 102 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 4.61 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.6 | ±0.6 % |
| Write | hardwoodColumnar[ZSTD] | 20.6 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 55.9 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.9 | ±2.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main714f483-SNAPSHOT ms | 1.1.0-main714f483-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 84.6 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 180 | ±0.7 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 122 | ±0.2 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.4 % |
