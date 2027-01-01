| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.88 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±2.7 % |
| Filter | hardwoodRowReader[matchAll] | 8.40 | ±0.0 % |
| Filter | hardwoodRowReader[selective] | 1.17 | ±2.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.62 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.3 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.25 | ±0.5 % |
| DictionaryFilter | hardwoodRowLtWide | 10.9 | ±2.8 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 272 | ±0.0 % |
| OneBrc | hardwoodColumnSplits | 83.8 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.7 | ±1.3 % |
| BinaryScan | hardwoodRowStrings | 226 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.00 | ±1.1 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.11 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.07 | ±0.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.7 (bimodal) | ±5.1 % |
| MixedRead | hardwoodRowIdCity | 8.41 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.18 | ±1.1 % |
| MixedRead | hardwoodRowIdTags | 37.7 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 96.2 | ±1.0 % |
| NestedScan | hardwoodRowReaderTyped | 88.0 | ±2.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 478 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 29.9 | ±0.7 % |
| FlatScan | hardwoodColumnar | 53.4 | ±0.3 % |
| FlatScan | hardwoodRowReaderIndexed | 83.9 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.1 | ±0.5 % |
| NarrowScan | hardwoodRowReaderIndexed | 37.4 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 55.8 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 4.62 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.1 | ±0.5 % |
| Write | hardwoodColumnar[ZSTD] | 19.8 | ±0.5 % |
| Write | hardwoodRow[ZSTD] | 49.3 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 | ±0.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.47 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.1 | ±0.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.6 | ±2.0 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.0 | ±0.0 % |
| S3Scan | hardwoodMultiFileScan | 164 | ±0.3 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±0.3 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| HardwoodBuild | verify | 37,405 | ±0.6 % |
