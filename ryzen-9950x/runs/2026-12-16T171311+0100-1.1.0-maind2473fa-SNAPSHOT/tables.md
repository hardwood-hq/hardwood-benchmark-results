| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.03 (bimodal) | ±2.9 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.32 | ±0.7 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.096 | ±1.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.67 | ±0.1 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.18 | ±0.2 % |
| DictionaryFilter | hardwoodRowLtWide | 10.9 | ±2.8 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.9 | ±0.4 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 221 | ±1.1 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.0 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.8 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.03 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.49 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.10 | ±0.5 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.8 | ±1.8 % |
| MixedRead | hardwoodRowIdCity | 8.57 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 | ±0.3 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 | ±0.3 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 103 | ±1.2 % |
| NestedScan | hardwoodRowReaderTyped | 107 | ±1.7 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 521 | ±0.5 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.4 | ±0.5 % |
| FlatScan | hardwoodColumnar | 54.2 | ±0.2 % |
| FlatScan | hardwoodRowReaderIndexed | 86.4 | ±0.7 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 104 | ±2.6 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.84 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 4.55 | ±0.6 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.6 | ±1.0 % |
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.6 % |
| Write | hardwoodRow[ZSTD] | 55.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 | ±0.9 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 | ±0.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.7 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.7 | ±0.9 % |
| Benchmark | Contender | 1.1.0-maind2473fa-SNAPSHOT ms | 1.1.0-maind2473fa-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.0 % |
| S3Scan | hardwoodLargeBloomLookup | 84.8 | ±0.8 % |
| S3Scan | hardwoodMultiFileScan | 180 | ±1.3 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±1.0 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.0 % |
