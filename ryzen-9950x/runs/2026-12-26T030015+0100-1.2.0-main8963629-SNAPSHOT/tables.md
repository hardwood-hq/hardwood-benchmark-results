| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.7 % |
| Filter | hardwoodRowReader[matchAll] | 8.21 | ±0.6 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±1.4 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.25 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.5 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.22 | ±2.1 % |
| DictionaryFilter | hardwoodRowLtWide | 10.6 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±1.2 % |
| OneBrc | hardwoodColumnSplits | 83.9 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.9 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 220 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.01 | ±1.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.20 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 6.15 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 (bimodal) | ±2.7 % |
| MixedRead | hardwoodRowIdCity | 8.56 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.16 | ±0.3 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±0.3 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 97.2 | ±1.8 % |
| NestedScan | hardwoodRowReaderTyped | 90.2 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 501 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.3 | ±0.3 % |
| FlatScan | hardwoodColumnar | 54.8 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 84.9 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.2 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 107 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.90 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 4.60 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.9 | ±0.2 % |
| Write | hardwoodColumnar[ZSTD] | 20.2 | ±0.4 % |
| Write | hardwoodRow[ZSTD] | 49.7 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.11 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.0 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.2 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main8963629-SNAPSHOT ms | 1.2.0-main8963629-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.0 % |
| S3Scan | hardwoodLargeBloomLookup | 82.1 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 164 | ±0.3 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±0.7 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.3 % |
