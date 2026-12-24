| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.70 | ±1.9 % |
| Filter | hardwoodRowReader[matchAll] | 37.1 | ±0.3 % |
| Filter | hardwoodRowReader[selective] | 6.01 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.399 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±0.8 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 125 | ±5.4 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.2 | ±0.5 % |
| DictionaryFilter | hardwoodRowLtWide | 42.0 | ±2.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,321 | ±0.6 % |
| OneBrc | hardwoodColumnSplits | 495 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 221 | ±0.8 % |
| BinaryScan | hardwoodRowStrings | 1,003 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.5 | ±0.5 % |
| NullableScan | hardwoodColumns[50] | 45.0 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.2 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 18.9 | ±0.1 % |
| MixedRead | hardwoodColumnIdTags | 25.4 | ±0.6 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.0 | ±0.2 % |
| MixedRead | hardwoodRowIdCity | 41.5 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.6 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.4 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 373 | ±0.8 % |
| NestedScan | hardwoodRowReaderTyped | 333 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,474 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 133 | ±1.4 % |
| FlatScan | hardwoodColumnar | 256 | ±0.9 % |
| FlatScan | hardwoodRowReaderIndexed | 381 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.9 | ±2.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 170 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 358 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±0.9 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 261 | ±0.7 % |
| Write | hardwoodColumnar[ZSTD] | 95.6 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 232 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.2 | ±0.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.9 | ±1.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 189 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 315 | ±1.5 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±1.9 % |
| S3Scan | hardwoodMultiFileScan | 513 | ±1.0 % |
| S3Scan | hardwoodProjectedScan | 173 | ±1.5 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 248 | ±1.3 % |
| S3Scan | hardwoodWideFilteredScan | 309 | ±2.1 % |
