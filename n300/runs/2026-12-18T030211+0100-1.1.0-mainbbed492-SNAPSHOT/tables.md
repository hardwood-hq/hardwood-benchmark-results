| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.0 % |
| Filter | hardwoodDefault[selective] | 4.69 | ±2.1 % |
| Filter | hardwoodRowReader[matchAll] | 37.2 | ±0.3 % |
| Filter | hardwoodRowReader[selective] | 6.02 | ±1.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.395 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.3 | ±1.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.0 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 43.7 | ±1.5 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,313 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 492 | ±0.4 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 217 | ±1.3 % |
| BinaryScan | hardwoodRowStrings | 1,000 | ±0.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 52.3 | ±1.1 % |
| NullableScan | hardwoodColumns[50] | 44.9 (not settled) | ±0.6 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 (not settled) | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 | ±0.9 % |
| MixedRead | hardwoodColumnIdTags | 26.2 | ±1.7 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.8 | ±0.7 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 394 | ±0.2 % |
| NestedScan | hardwoodRowReaderTyped | 416 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,507 | ±0.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 132 | ±1.5 % |
| FlatScan | hardwoodColumnar | 251 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 381 | ±1.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.3 | ±1.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 353 | ±2.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 273 (not settled) | ±2.0 % |
| Write | hardwoodColumnar[ZSTD] | 102 | ±1.1 % |
| Write | hardwoodRow[ZSTD] | 286 | ±0.7 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.1 | ±0.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.2 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 195 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 311 | ±1.7 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±2.7 % |
| S3Scan | hardwoodMultiFileScan | 453 | ±8.1 % |
| S3Scan | hardwoodProjectedScan | 175 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 243 | ±2.5 % |
| S3Scan | hardwoodWideFilteredScan | 310 | ±2.1 % |
