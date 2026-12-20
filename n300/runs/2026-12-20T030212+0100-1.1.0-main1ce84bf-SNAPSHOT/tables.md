| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 4.83 | ±2.4 % |
| Filter | hardwoodRowReader[matchAll] | 37.1 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 6.02 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.401 | ±3.7 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 | ±1.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 43.0 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,307 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 494 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 220 | ±1.1 % |
| BinaryScan | hardwoodRowStrings | 1,011 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 49.2 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 45.3 (not settled) | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 (not settled) | ±1.1 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 25.7 | ±1.4 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.4 | ±0.5 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 | ±0.0 % |
| MixedRead | hardwoodRowIdTags | 133 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 393 | ±0.2 % |
| NestedScan | hardwoodRowReaderTyped | 414 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,501 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 127 | ±1.8 % |
| FlatScan | hardwoodColumnar | 254 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 398 | ±1.6 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.8 | ±3.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 170 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 356 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 270 | ±0.9 % |
| Write | hardwoodColumnar[ZSTD] | 97.3 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 237 (not settled) | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.3 | ±0.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.1 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.5 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 197 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 313 | ±0.4 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±3.1 % |
| S3Scan | hardwoodMultiFileScan | 517 | ±10.5 % |
| S3Scan | hardwoodProjectedScan | 175 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 248 | ±2.3 % |
| S3Scan | hardwoodWideFilteredScan | 310 | ±0.4 % |
