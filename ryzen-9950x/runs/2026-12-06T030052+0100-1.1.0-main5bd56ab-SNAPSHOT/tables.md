| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.31 | ±0.0 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.68 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.37 | ±0.2 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±4.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.8 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.5 | ±0.5 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.4 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.0 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.03 | ±0.7 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.54 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 6.19 | ±0.5 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.8 | ±1.4 % |
| MixedRead | hardwoodRowIdCity | 8.57 | ±0.0 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.19 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 37.6 | ±1.0 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.5 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 31.6 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 522 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.3 | ±0.5 % |
| FlatScan | hardwoodColumnar | 58.9 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 88.0 | ±1.6 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.0 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 106 | ±3.0 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.86 | ±0.0 % |
| FixedSizeListScan | rowFast[768] | 4.59 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 55.7 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.03 | ±0.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.43 | ±0.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.3 | ±1.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main5bd56ab-SNAPSHOT ms | 1.1.0-main5bd56ab-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.0 % |
| S3Scan | hardwoodLargeBloomLookup | 85.5 | ±0.3 % |
| S3Scan | hardwoodMultiFileScan | 182 | ±2.0 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.5 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 | ±0.5 % |
| S3Scan | hardwoodWideFilteredScan | 213 | ±0.5 % |
