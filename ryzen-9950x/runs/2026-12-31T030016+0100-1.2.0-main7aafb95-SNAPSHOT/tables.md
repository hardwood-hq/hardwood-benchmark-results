| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±1.8 % |
| Filter | hardwoodRowReader[matchAll] | 8.11 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.19 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±1.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 | ±0.0 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.63 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.0 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.20 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 10.6 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 279 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.8 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.7 | ±1.3 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.99 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.09 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.08 | ±0.2 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 (bimodal) | ±4.2 % |
| MixedRead | hardwoodRowIdCity | 8.42 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.02 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 38.5 | ±1.4 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 96.0 | ±0.4 % |
| NestedScan | hardwoodRowReaderTyped | 91.5 | ±2.0 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 481 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 29.8 | ±0.7 % |
| FlatScan | hardwoodColumnar | 53.6 | ±0.9 % |
| FlatScan | hardwoodRowReaderIndexed | 84.0 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.1 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 37.5 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 55.9 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.87 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 4.60 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.5 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 19.7 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 49.3 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.09 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.2 | ±1.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 81.8 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 164 | ±0.3 % |
| S3Scan | hardwoodProjectedScan | 111 | ±0.1 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 114 | ±0.5 % |
| S3Scan | hardwoodWideFilteredScan | 204 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| HardwoodBuild | verify | 36,965 | ±0.2 % |
