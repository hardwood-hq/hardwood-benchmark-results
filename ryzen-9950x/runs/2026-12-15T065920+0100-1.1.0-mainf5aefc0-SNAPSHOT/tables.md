| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±0.2 % |
| Filter | hardwoodRowReader[matchAll] | 8.14 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.32 | ±0.7 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±1.0 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.69 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.21 | ±0.6 % |
| DictionaryFilter | hardwoodRowLtWide | 10.9 | ±3.3 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.6 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.4 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.7 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.03 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 6.13 | ±0.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.9 (bimodal) | ±5.5 % |
| MixedRead | hardwoodRowIdCity | 8.57 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.18 | ±0.5 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 102 | ±1.1 % |
| NestedScan | hardwoodRowReaderTyped | 105 | ±1.6 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 518 | ±0.4 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.3 | ±0.8 % |
| FlatScan | hardwoodColumnar | 53.9 | ±0.2 % |
| FlatScan | hardwoodRowReaderIndexed | 85.5 | ±0.7 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 104 | ±2.1 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 4.59 | ±0.9 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.7 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.5 % |
| Write | hardwoodRow[ZSTD] | 55.7 | ±0.4 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 6.98 | ±1.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.3 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.1 | ±0.9 % |
| Benchmark | Contender | 1.1.0-mainf5aefc0-SNAPSHOT ms | 1.1.0-mainf5aefc0-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 84.8 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 181 | ±2.4 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 | ±1.3 % |
| S3Scan | hardwoodWideFilteredScan | 213 | ±0.3 % |
