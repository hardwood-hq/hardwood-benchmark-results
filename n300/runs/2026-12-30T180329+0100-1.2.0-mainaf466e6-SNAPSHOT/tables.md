| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.9 % |
| Filter | hardwoodDefault[selective] | 4.66 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 36.7 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 5.62 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.400 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 | ±1.6 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.4 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 121 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 41.8 | ±1.9 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,304 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 219 | ±0.6 % |
| BinaryScan | hardwoodRowStrings | 996 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.8 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 45.0 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.2 | ±0.1 % |
| MixedRead | hardwoodColumnIdCityFiltered | 18.8 | ±0.0 % |
| MixedRead | hardwoodColumnIdTags | 26.8 | ±2.0 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.1 | ±1.0 % |
| MixedRead | hardwoodRowIdCity | 41.0 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 370 | ±0.4 % |
| NestedScan | hardwoodRowReaderTyped | 331 | ±0.9 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,474 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 133 | ±2.3 % |
| FlatScan | hardwoodColumnar | 255 | ±0.1 % |
| FlatScan | hardwoodRowReaderIndexed | 372 | ±2.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 92.3 | ±1.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 165 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 187 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.8 | ±0.2 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 249 (not settled) | ±1.0 % |
| Write | hardwoodColumnar[ZSTD] | 94.5 | ±0.6 % |
| Write | hardwoodRow[ZSTD] | 224 | ±1.0 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.8 | ±1.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.7 | ±0.7 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.5 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 180 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainaf466e6-SNAPSHOT ms | 1.2.0-mainaf466e6-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 287 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 95.7 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 368 | ±1.3 % |
| S3Scan | hardwoodProjectedScan | 154 | ±0.5 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 200 | ±2.5 % |
| S3Scan | hardwoodWideFilteredScan | 271 | ±0.2 % |
