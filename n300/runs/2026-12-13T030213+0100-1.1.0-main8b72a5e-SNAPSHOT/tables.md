| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 4.62 | ±2.1 % |
| Filter | hardwoodRowReader[matchAll] | 36.3 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 6.06 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.398 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±1.5 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.8 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.1 % |
| DictionaryFilter | hardwoodRowLtWide | 43.9 | ±2.6 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,309 | ±0.5 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 1,004 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 52.2 (not settled) | ±0.6 % |
| NullableScan | hardwoodColumns[50] | 45.1 (not settled) | ±0.1 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.6 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 25.4 | ±1.0 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.2 | ±0.8 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.3 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 133 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.5 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 136 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,721 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 141 | ±0.6 % |
| FlatScan | hardwoodColumnar | 267 | ±1.4 % |
| FlatScan | hardwoodRowReaderIndexed | 437 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 94.5 | ±0.8 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 353 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.6 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 101 | ±0.7 % |
| Write | hardwoodRow[ZSTD] | 281 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.8 | ±1.8 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.6 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 195 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main8b72a5e-SNAPSHOT ms | 1.1.0-main8b72a5e-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 311 | ±0.7 % |
| S3Scan | hardwoodLargeBloomLookup | 111 | ±2.3 % |
| S3Scan | hardwoodMultiFileScan | 482 | ±4.3 % |
| S3Scan | hardwoodProjectedScan | 173 | ±1.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 243 | ±0.9 % |
| S3Scan | hardwoodWideFilteredScan | 305 | ±2.3 % |
