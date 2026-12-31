| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.3 | ±0.5 % |
| Filter | hardwoodDefault[selective] | 4.66 (bimodal) | ±4.3 % |
| Filter | hardwoodRowReader[matchAll] | 36.6 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 5.61 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.400 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±1.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 121 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.5 % |
| DictionaryFilter | hardwoodRowLtWide | 42.1 | ±3.9 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,302 (not settled) | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 491 | ±2.0 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±1.3 % |
| BinaryScan | hardwoodRowStrings | 1,003 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.6 | ±0.8 % |
| NullableScan | hardwoodColumns[50] | 44.6 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.2 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 18.8 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 25.5 | ±0.6 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.6 | ±0.9 % |
| MixedRead | hardwoodRowIdCity | 40.9 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 96.9 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 370 | ±0.7 % |
| NestedScan | hardwoodRowReaderTyped | 330 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,467 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 130 | ±1.8 % |
| FlatScan | hardwoodColumnar | 251 | ±0.1 % |
| FlatScan | hardwoodRowReaderIndexed | 384 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 94.3 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 164 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 186 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.7 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 249 (not settled) | ±0.7 % |
| Write | hardwoodColumnar[ZSTD] | 92.9 | ±0.4 % |
| Write | hardwoodRow[ZSTD] | 226 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.0 | ±0.4 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 96.5 | ±0.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 176 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main7aafb95-SNAPSHOT ms | 1.2.0-main7aafb95-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 286 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 96.7 | ±0.4 % |
| S3Scan | hardwoodMultiFileScan | 365 | ±1.5 % |
| S3Scan | hardwoodProjectedScan | 154 | ±0.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 194 | ±1.2 % |
| S3Scan | hardwoodWideFilteredScan | 272 | ±0.8 % |
