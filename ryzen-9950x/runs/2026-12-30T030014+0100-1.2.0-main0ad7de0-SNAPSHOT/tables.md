| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 1.05 | ±1.5 % |
| Filter | hardwoodRowReader[matchAll] | 8.19 | ±0.3 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.25 | ±0.4 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.3 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.18 | ±0.5 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±2.9 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 278 | ±1.0 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.5 | ±0.7 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.00 | ±0.5 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.13 | ±1.5 % |
| MixedRead | hardwoodColumnIdTags | 6.09 | ±0.9 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.7 (bimodal) | ±5.2 % |
| MixedRead | hardwoodRowIdCity | 8.93 | ±0.7 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.18 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 37.7 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 98.0 (bimodal) | ±3.1 % |
| NestedScan | hardwoodRowReaderTyped | 89.4 | ±2.4 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 489 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.0 | ±0.5 % |
| FlatScan | hardwoodColumnar | 54.4 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 85.3 | ±1.9 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.1 | ±0.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 106 | ±1.3 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.0 % |
| FixedSizeListScan | rowFast[768] | 4.57 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.8 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 20.2 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 49.4 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.09 | ±0.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.0 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 27.9 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.2 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 164 | ±0.2 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.1 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±0.1 % |
| S3Scan | hardwoodWideFilteredScan | 204 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main0ad7de0-SNAPSHOT ms | 1.2.0-main0ad7de0-SNAPSHOT spread |
|---|---|---:|---:|
| HardwoodBuild | verify | 36,085 | ±0.8 % |
