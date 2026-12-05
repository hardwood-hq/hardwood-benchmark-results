| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.88 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 1.04 | ±0.5 % |
| Filter | hardwoodRowReader[matchAll] | 8.17 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.32 | ±1.6 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 | ±0.1 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.69 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.35 | ±0.2 % |
| DictionaryFilter | hardwoodRowLtWide | 11.1 | ±4.5 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.8 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.5 | ±0.0 % |
| BinaryScan | hardwoodRowStrings | 222 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.02 | ±0.5 % |
| MixedRead | hardwoodColumnIdCityFiltered | 6.28 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 6.70 | ±0.2 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.4 | ±1.0 % |
| MixedRead | hardwoodRowIdCity | 8.40 | ±0.4 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.02 | ±1.4 % |
| MixedRead | hardwoodRowIdTags | 38.0 | ±0.5 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 32.0 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 522 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.2 | ±0.4 % |
| FlatScan | hardwoodColumnar | 58.9 | ±1.7 % |
| FlatScan | hardwoodRowReaderIndexed | 88.2 | ±2.0 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.0 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 100 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.84 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.59 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.2 | ±0.6 % |
| Write | hardwoodRow[ZSTD] | 55.1 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.06 | ±0.1 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.46 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.5 | ±2.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.8 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main163e440-SNAPSHOT ms | 1.1.0-main163e440-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 85.1 | ±0.4 % |
| S3Scan | hardwoodMultiFileScan | 183 | ±1.2 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 | ±0.2 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.3 % |
