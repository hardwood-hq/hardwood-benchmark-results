| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.6 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.76 | ±2.1 % |
| Filter | hardwoodRowReader[matchAll] | 36.4 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.06 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.407 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.1 | ±1.6 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.8 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±1.2 % |
| DictionaryFilter | hardwoodRowLtWide | 44.7 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,304 | ±0.7 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 214 | ±0.5 % |
| BinaryScan | hardwoodRowStrings | 1,007 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 53.2 | ±0.9 % |
| NullableScan | hardwoodColumns[50] | 45.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.9 | ±0.6 % |
| MixedRead | hardwoodColumnIdCityFiltered | 25.7 | ±1.2 % |
| MixedRead | hardwoodColumnIdTags | 32.5 | ±0.6 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 63.5 | ±1.4 % |
| MixedRead | hardwoodRowIdCity | 39.2 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.2 | ±0.4 % |
| MixedRead | hardwoodRowIdTags | 135 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 99.2 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 140 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,714 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 139 | ±1.3 % |
| FlatScan | hardwoodColumnar | 266 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 423 | ±1.9 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 92.8 | ±2.5 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 342 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.3 | ±0.6 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 102 | ±1.2 % |
| Write | hardwoodRow[ZSTD] | 279 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.7 | ±1.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.0 | ±1.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.5 | ±0.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 195 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 310 | ±0.8 % |
| S3Scan | hardwoodLargeBloomLookup | 111 | ±1.2 % |
| S3Scan | hardwoodMultiFileScan | 490 | ±5.3 % |
| S3Scan | hardwoodProjectedScan | 177 | ±0.5 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 239 | ±3.6 % |
| S3Scan | hardwoodWideFilteredScan | 309 | ±1.0 % |
