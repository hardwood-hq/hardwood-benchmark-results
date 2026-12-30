| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±2.2 % |
| Filter | hardwoodRowReader[matchAll] | 8.08 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.22 | ±1.5 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.096 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.64 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.0 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.19 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 10.6 | ±2.4 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 279 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.7 | ±0.1 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.98 | ±0.5 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.07 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.09 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 (bimodal) | ±4.7 % |
| MixedRead | hardwoodRowIdCity | 8.44 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.00 | ±1.0 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±1.0 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 96.6 | ±1.5 % |
| NestedScan | hardwoodRowReaderTyped | 88.3 | ±1.6 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 481 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.2 | ±0.1 % |
| FlatScan | hardwoodColumnar | 53.6 | ±0.1 % |
| FlatScan | hardwoodRowReaderIndexed | 84.2 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.1 | ±0.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 37.4 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 55.2 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.88 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 4.58 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.4 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 19.8 | ±0.0 % |
| Write | hardwoodRow[ZSTD] | 49.5 | ±1.0 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 | ±0.8 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.6 | ±2.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.3 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.0 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 165 | ±0.4 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 116 | ±0.7 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| HardwoodBuild | verify | 36,963 | ±0.5 % |
