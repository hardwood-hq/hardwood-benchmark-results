| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.85 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 8.20 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±1.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.72 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.4 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.20 | ±2.1 % |
| DictionaryFilter | hardwoodRowLtWide | 10.8 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.9 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.7 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.01 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.16 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.15 | ±0.9 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.2 (bimodal) | ±4.0 % |
| MixedRead | hardwoodRowIdCity | 8.55 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.16 | ±1.2 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±0.6 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 99.0 | ±0.5 % |
| NestedScan | hardwoodRowReaderTyped | 92.1 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 501 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.2 | ±0.2 % |
| FlatScan | hardwoodColumnar | 54.5 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 85.5 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.2 | ±0.4 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 105 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.88 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.63 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.8 | ±1.8 % |
| Write | hardwoodColumnar[ZSTD] | 20.4 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 49.8 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 | ±1.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.0 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.0 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.0 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 163 | ±0.4 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±0.7 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.4 % |
