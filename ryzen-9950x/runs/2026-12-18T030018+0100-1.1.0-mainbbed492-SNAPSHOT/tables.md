| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.88 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±0.1 % |
| Filter | hardwoodRowReader[matchAll] | 8.18 | ±0.5 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±1.3 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±1.5 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.4 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.21 (not settled) | ±0.8 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±1.8 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 274 | ±1.6 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.7 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.5 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.03 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.49 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 6.10 | ±0.2 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 | ±1.5 % |
| MixedRead | hardwoodRowIdCity | 8.53 | ±0.5 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 37.6 | ±0.5 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±1.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 101 | ±0.3 % |
| NestedScan | hardwoodRowReaderTyped | 106 | ±1.3 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 501 | ±0.6 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.1 | ±0.6 % |
| FlatScan | hardwoodColumnar | 53.9 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 85.5 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.1 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 103 | ±1.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 4.61 | ±0.6 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.0 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.7 % |
| Write | hardwoodRow[ZSTD] | 55.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.7 | ±2.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.5 | ±0.3 % |
| Benchmark | Contender | 1.1.0-mainbbed492-SNAPSHOT ms | 1.1.0-mainbbed492-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 85.1 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 182 | ±0.8 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±0.8 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.2 % |
