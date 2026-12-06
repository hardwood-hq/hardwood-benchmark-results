| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.6 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.66 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 36.4 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 6.03 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.405 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.0 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.1 % |
| DictionaryFilter | hardwoodRowLtWide | 45.3 | ±3.7 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,307 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 215 | ±4.1 % |
| BinaryScan | hardwoodRowStrings | 1,003 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 53.2 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 45.3 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.8 (not settled) | ±0.9 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 26.3 | ±0.8 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.5 | ±1.7 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.0 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 136 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,676 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 137 | ±1.9 % |
| FlatScan | hardwoodColumnar | 267 | ±0.9 % |
| FlatScan | hardwoodRowReaderIndexed | 438 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 93.0 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 352 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.3 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 102 | ±0.9 % |
| Write | hardwoodRow[ZSTD] | 281 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.2 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.1 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 305 | ±1.3 % |
| S3Scan | hardwoodLargeBloomLookup | 113 | ±1.9 % |
| S3Scan | hardwoodMultiFileScan | 496 | ±8.0 % |
| S3Scan | hardwoodProjectedScan | 175 | ±1.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 247 | ±2.6 % |
| S3Scan | hardwoodWideFilteredScan | 308 | ±1.4 % |
