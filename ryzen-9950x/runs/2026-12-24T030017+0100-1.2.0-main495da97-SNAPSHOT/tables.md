| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.1 % |
| Filter | hardwoodRowReader[matchAll] | 8.18 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.26 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.72 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.3 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.26 | ±1.7 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±3.7 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 274 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 83.6 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.5 | ±0.1 % |
| BinaryScan | hardwoodRowStrings | 220 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.0 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.97 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.13 | ±0.6 % |
| MixedRead | hardwoodColumnIdTags | 6.11 | ±0.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.0 | ±2.4 % |
| MixedRead | hardwoodRowIdCity | 8.60 | ±0.5 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.26 | ±0.3 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.1 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 97.2 | ±0.9 % |
| NestedScan | hardwoodRowReaderTyped | 89.3 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 496 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.0 | ±0.4 % |
| FlatScan | hardwoodColumnar | 54.2 | ±0.3 % |
| FlatScan | hardwoodRowReaderIndexed | 85.5 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 105 (bimodal) | ±4.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 4.63 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.1 | ±0.9 % |
| Write | hardwoodColumnar[ZSTD] | 20.1 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 53.6 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.00 | ±0.7 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 | ±1.7 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.5 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main495da97-SNAPSHOT ms | 1.2.0-main495da97-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 85.4 | ±0.3 % |
| S3Scan | hardwoodMultiFileScan | 183 | ±0.4 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±1.1 % |
| S3Scan | hardwoodWideFilteredScan | 213 | ±0.1 % |
