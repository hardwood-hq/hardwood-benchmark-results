| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.85 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.06 | ±0.8 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.28 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.72 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.21 | ±1.0 % |
| DictionaryFilter | hardwoodRowLtWide | 10.7 | ±2.5 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.0 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 223 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.04 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.49 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 6.13 | ±0.7 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 | ±0.5 % |
| MixedRead | hardwoodRowIdCity | 8.57 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.20 | ±0.3 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 102 | ±1.9 % |
| NestedScan | hardwoodRowReaderTyped | 105 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 500 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 29.9 | ±0.0 % |
| FlatScan | hardwoodColumnar | 54.1 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 85.5 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 104 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.83 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 4.58 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.7 | ±1.2 % |
| Write | hardwoodColumnar[ZSTD] | 20.4 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 54.8 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.07 | ±0.7 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 | ±1.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.5 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.4 % |
| S3Scan | hardwoodLargeBloomLookup | 84.7 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 181 | ±1.0 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±1.6 % |
| S3Scan | hardwoodWideFilteredScan | 213 | ±0.1 % |
