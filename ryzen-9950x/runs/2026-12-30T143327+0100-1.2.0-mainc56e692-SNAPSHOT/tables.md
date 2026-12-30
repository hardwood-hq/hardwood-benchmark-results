| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.6 % |
| Filter | hardwoodRowReader[matchAll] | 8.09 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.19 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.65 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.1 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.18 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 10.8 | ±2.5 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 280 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.98 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.11 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.08 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.0 (bimodal) | ±3.8 % |
| MixedRead | hardwoodRowIdCity | 8.44 | ±0.4 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.01 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 | ±0.9 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 96.7 | ±0.6 % |
| NestedScan | hardwoodRowReaderTyped | 88.4 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 487 | ±1.0 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.0 | ±0.6 % |
| FlatScan | hardwoodColumnar | 54.2 | ±1.0 % |
| FlatScan | hardwoodRowReaderIndexed | 84.5 | ±0.9 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.2 | ±0.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 37.6 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 88.8 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.88 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.60 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.0 | ±1.2 % |
| Write | hardwoodColumnar[ZSTD] | 20.0 | ±0.5 % |
| Write | hardwoodRow[ZSTD] | 49.7 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.10 | ±0.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.3 | ±1.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 27.0 | ±1.1 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.2 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 165 | ±0.3 % |
| S3Scan | hardwoodProjectedScan | 111 | ±0.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 114 | ±0.6 % |
| S3Scan | hardwoodWideFilteredScan | 204 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| HardwoodBuild | verify | 37,779 | ±2.4 % |
