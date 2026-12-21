| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.82 | ±2.1 % |
| Filter | hardwoodRowReader[matchAll] | 37.1 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.08 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.398 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.6 | ±0.9 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 42.9 | ±2.7 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,320 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 491 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 220 | ±6.4 % |
| BinaryScan | hardwoodRowStrings | 1,001 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 49.1 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 45.2 (not settled) | ±0.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 (not settled) | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 | ±0.6 % |
| MixedRead | hardwoodColumnIdTags | 26.0 | ±1.9 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.3 (bimodal) | ±2.8 % |
| MixedRead | hardwoodRowIdCity | 39.8 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.0 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 391 | ±0.5 % |
| NestedScan | hardwoodRowReaderTyped | 416 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,505 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 131 | ±1.0 % |
| FlatScan | hardwoodColumnar | 253 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 383 | ±2.5 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 92.7 | ±1.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 171 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 356 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±0.9 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 271 | ±1.1 % |
| Write | hardwoodColumnar[ZSTD] | 97.4 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 237 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.4 | ±1.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.8 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 198 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 309 | ±1.3 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±2.2 % |
| S3Scan | hardwoodMultiFileScan | 528 | ±8.0 % |
| S3Scan | hardwoodProjectedScan | 174 | ±0.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 244 | ±2.7 % |
| S3Scan | hardwoodWideFilteredScan | 307 | ±1.0 % |
