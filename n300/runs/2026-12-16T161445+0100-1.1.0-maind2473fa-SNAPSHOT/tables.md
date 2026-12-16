| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 4.65 | ±2.7 % |
| Filter | hardwoodRowReader[matchAll] | 36.3 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.03 | ±0.8 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.397 | ±0.7 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.7 | ±0.7 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.6 % |
| DictionaryFilter | hardwoodRowLtWide | 42.2 | ±2.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,310 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 490 (not settled) | ±0.5 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 217 | ±0.7 % |
| BinaryScan | hardwoodRowStrings | 1,006 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 52.2 | ±0.7 % |
| NullableScan | hardwoodColumns[50] | 45.0 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.7 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 25.7 | ±0.5 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 61.1 | ±0.6 % |
| MixedRead | hardwoodRowIdCity | 39.8 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 133 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 389 | ±1.7 % |
| NestedScan | hardwoodRowReaderTyped | 413 | ±2.0 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,700 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 133 | ±0.6 % |
| FlatScan | hardwoodColumnar | 252 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 380 (bimodal) | ±3.0 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.9 | ±2.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 168 | ±1.7 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 350 | ±2.0 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±1.0 % |
| FixedSizeListScan | rowFast[768] | 19.7 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 273 (not settled) | ±1.0 % |
| Write | hardwoodColumnar[ZSTD] | 103 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 283 | ±1.1 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.3 | ±1.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 101 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 198 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 313 | ±1.0 % |
| S3Scan | hardwoodLargeBloomLookup | 111 | ±0.8 % |
| S3Scan | hardwoodMultiFileScan | 478 | ±5.6 % |
| S3Scan | hardwoodProjectedScan | 177 | ±0.8 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 252 | ±0.5 % |
| S3Scan | hardwoodWideFilteredScan | 308 | ±0.3 % |
