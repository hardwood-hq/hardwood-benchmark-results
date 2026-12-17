| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.85 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.18 | ±0.9 % |
| DictionaryFilter | hardwoodRowLtWide | 10.6 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 224 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.02 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.07 | ±0.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 | ±2.0 % |
| MixedRead | hardwoodRowIdCity | 8.57 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 | ±0.7 % |
| MixedRead | hardwoodRowIdTags | 37.6 | ±1.7 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 102 | ±0.4 % |
| NestedScan | hardwoodRowReaderTyped | 106 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 522 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.4 | ±0.1 % |
| FlatScan | hardwoodColumnar | 54.1 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 85.3 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 102 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.59 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.9 | ±0.9 % |
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 55.5 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.09 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.5 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.7 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 182 | ±1.5 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±0.7 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.6 % |
