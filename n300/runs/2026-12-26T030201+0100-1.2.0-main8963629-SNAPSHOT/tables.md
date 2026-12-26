| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.6 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.88 | ±2.5 % |
| Filter | hardwoodRowReader[matchAll] | 37.3 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 6.06 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.403 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 | ±1.9 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.1 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 125 | ±1.8 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 42.9 | ±2.3 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,309 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 491 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±1.3 % |
| BinaryScan | hardwoodRowStrings | 1,002 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.7 | ±0.5 % |
| NullableScan | hardwoodColumns[50] | 45.1 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.3 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.5 % |
| MixedRead | hardwoodColumnIdTags | 25.6 | ±3.2 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.9 | ±2.2 % |
| MixedRead | hardwoodRowIdCity | 41.5 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.9 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 374 | ±0.9 % |
| NestedScan | hardwoodRowReaderTyped | 334 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,509 | ±1.8 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 136 | ±0.9 % |
| FlatScan | hardwoodColumnar | 254 | ±1.1 % |
| FlatScan | hardwoodRowReaderIndexed | 395 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 95.8 | ±1.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 174 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 361 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.8 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 19.9 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 252 | ±0.6 % |
| Write | hardwoodColumnar[ZSTD] | 95.0 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 224 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.5 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.0 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 186 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 287 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 95.6 | ±0.0 % |
| S3Scan | hardwoodMultiFileScan | 365 | ±2.6 % |
| S3Scan | hardwoodProjectedScan | 154 | ±0.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 196 (not settled) | ±2.0 % |
| S3Scan | hardwoodWideFilteredScan | 273 | ±1.2 % |
