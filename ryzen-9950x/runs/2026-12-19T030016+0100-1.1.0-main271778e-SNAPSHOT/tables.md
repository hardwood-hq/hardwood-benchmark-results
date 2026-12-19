| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±1.5 % |
| Filter | hardwoodRowReader[matchAll] | 8.17 | ±0.7 % |
| Filter | hardwoodRowReader[selective] | 1.29 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.20 | ±1.1 % |
| DictionaryFilter | hardwoodRowLtWide | 11.1 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 274 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.8 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 224 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.03 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.50 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.08 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.3 | ±2.3 % |
| MixedRead | hardwoodRowIdCity | 8.56 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.36 | ±1.5 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±0.4 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 104 | ±2.3 % |
| NestedScan | hardwoodRowReaderTyped | 106 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 499 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 29.9 | ±0.3 % |
| FlatScan | hardwoodColumnar | 54.0 | ±0.1 % |
| FlatScan | hardwoodRowReaderIndexed | 85.4 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 107 | ±2.8 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 4.58 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.3 | ±0.6 % |
| Write | hardwoodColumnar[ZSTD] | 20.4 | ±0.5 % |
| Write | hardwoodRow[ZSTD] | 55.0 | ±2.4 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.06 | ±0.4 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.6 | ±1.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.4 % |
| S3Scan | hardwoodLargeBloomLookup | 85.1 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 183 | ±0.8 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 | ±0.3 % |
| S3Scan | hardwoodWideFilteredScan | 213 | ±0.3 % |
