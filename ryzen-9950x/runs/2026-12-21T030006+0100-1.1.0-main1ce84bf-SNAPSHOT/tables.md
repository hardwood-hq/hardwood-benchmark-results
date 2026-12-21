| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.05 | ±1.2 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.3 % |
| Filter | hardwoodRowReader[selective] | 1.30 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.24 | ±1.9 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.6 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.4 % |
| BinaryScan | hardwoodRowStrings | 223 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.5 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.02 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.46 | ±0.0 % |
| MixedRead | hardwoodColumnIdTags | 6.08 | ±0.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.2 | ±0.3 % |
| MixedRead | hardwoodRowIdCity | 8.56 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 | ±0.8 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 103 (bimodal) | ±18.4 % |
| NestedScan | hardwoodRowReaderTyped | 107 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 503 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 29.9 | ±0.4 % |
| FlatScan | hardwoodColumnar | 54.3 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 85.2 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 104 | ±3.1 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.84 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.57 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 66.0 | ±1.3 % |
| Write | hardwoodColumnar[ZSTD] | 20.4 | ±0.5 % |
| Write | hardwoodRow[ZSTD] | 54.6 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 | ±0.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.8 | ±1.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.0 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main1ce84bf-SNAPSHOT ms | 1.1.0-main1ce84bf-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.6 % |
| S3Scan | hardwoodLargeBloomLookup | 84.9 | ±0.4 % |
| S3Scan | hardwoodMultiFileScan | 182 | ±1.0 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±1.1 % |
| S3Scan | hardwoodWideFilteredScan | 211 | ±0.4 % |
