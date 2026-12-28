| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±1.4 % |
| Filter | hardwoodRowReader[matchAll] | 8.20 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.6 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.20 | ±0.8 % |
| DictionaryFilter | hardwoodRowLtWide | 10.4 | ±1.3 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.5 | ±0.4 % |
| BinaryScan | hardwoodRowStrings | 220 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.00 | ±0.6 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.17 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.15 | ±0.4 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 | ±0.6 % |
| MixedRead | hardwoodRowIdCity | 8.59 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.15 | ±0.5 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±0.3 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 98.6 | ±0.7 % |
| NestedScan | hardwoodRowReaderTyped | 89.0 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 502 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.2 | ±0.1 % |
| FlatScan | hardwoodColumnar | 54.6 | ±1.0 % |
| FlatScan | hardwoodRowReaderIndexed | 84.7 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.2 | ±0.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 107 (bimodal) | ±2.8 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.87 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 4.58 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.5 | ±1.2 % |
| Write | hardwoodColumnar[ZSTD] | 20.3 | ±0.7 % |
| Write | hardwoodRow[ZSTD] | 49.7 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 | ±0.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.0 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.0 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main2f9b5a5-SNAPSHOT ms | 1.2.0-main2f9b5a5-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.0 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 164 | ±0.3 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 116 | ±0.4 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.4 % |
