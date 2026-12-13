| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.6 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.32 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.70 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.36 | ±0.2 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±1.5 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±1.2 % |
| OneBrc | hardwoodColumnSplits | 83.8 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 220 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.02 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.15 | ±0.4 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.3 (bimodal) | ±5.1 % |
| MixedRead | hardwoodRowIdCity | 8.55 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.36 | ±1.2 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.4 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.0 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 31.9 | ±1.5 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 519 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.3 | ±0.7 % |
| FlatScan | hardwoodColumnar | 58.5 | ±1.0 % |
| FlatScan | hardwoodRowReaderIndexed | 87.4 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.8 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 102 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.61 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.6 | ±0.7 % |
| Write | hardwoodRow[ZSTD] | 55.5 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 | ±0.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.47 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.8 | ±1.7 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.8 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.3 % |
| S3Scan | hardwoodMultiFileScan | 180 | ±1.2 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 | ±0.7 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.4 % |
