| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.3 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.67 | ±2.0 % |
| Filter | hardwoodRowReader[matchAll] | 37.1 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 5.98 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.401 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.3 | ±0.7 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±1.0 % |
| DictionaryFilter | hardwoodRowLtWide | 42.7 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,308 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 495 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 219 | ±1.6 % |
| BinaryScan | hardwoodRowStrings | 1,002 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 52.6 | ±0.9 % |
| NullableScan | hardwoodColumns[50] | 45.0 (not settled) | ±0.3 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 (not settled) | ±0.8 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 25.4 | ±0.8 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.9 | ±0.4 % |
| MixedRead | hardwoodRowIdCity | 39.8 | ±0.0 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 390 | ±1.7 % |
| NestedScan | hardwoodRowReaderTyped | 421 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,694 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 134 | ±1.7 % |
| FlatScan | hardwoodColumnar | 254 | ±0.1 % |
| FlatScan | hardwoodRowReaderIndexed | 381 | ±2.9 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 94.3 | ±1.7 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 352 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±1.0 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 276 (not settled) | ±2.7 % |
| Write | hardwoodColumnar[ZSTD] | 105 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 282 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.0 | ±0.7 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.4 | ±1.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 101 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 198 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main08343e2-SNAPSHOT ms | 1.1.0-main08343e2-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 309 | ±2.3 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±1.8 % |
| S3Scan | hardwoodMultiFileScan | 503 | ±8.2 % |
| S3Scan | hardwoodProjectedScan | 174 | ±0.8 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 239 | ±1.3 % |
| S3Scan | hardwoodWideFilteredScan | 310 | ±0.9 % |
