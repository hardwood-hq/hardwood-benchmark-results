| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.5 % |
| Filter | hardwoodDefault[selective] | 4.88 | ±2.0 % |
| Filter | hardwoodRowReader[matchAll] | 37.1 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 6.06 | ±1.1 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.399 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±0.5 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 122 | ±1.6 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.2 | ±0.0 % |
| DictionaryFilter | hardwoodRowLtWide | 43.8 | ±1.9 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,316 | ±0.5 % |
| OneBrc | hardwoodColumnSplits | 494 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±0.5 % |
| BinaryScan | hardwoodRowStrings | 996 | ±1.3 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.8 | ±0.6 % |
| NullableScan | hardwoodColumns[50] | 45.0 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.3 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 26.0 | ±3.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.0 | ±0.5 % |
| MixedRead | hardwoodRowIdCity | 41.5 | ±0.0 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.5 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.8 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 374 | ±0.2 % |
| NestedScan | hardwoodRowReaderTyped | 334 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,493 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 133 | ±0.7 % |
| FlatScan | hardwoodColumnar | 254 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 405 | ±1.0 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 95.0 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 170 | ±1.6 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 358 | ±1.0 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.8 | ±0.6 % |
| FixedSizeListScan | rowFast[768] | 19.8 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 261 | ±0.2 % |
| Write | hardwoodColumnar[ZSTD] | 96.5 | ±1.2 % |
| Write | hardwoodRow[ZSTD] | 231 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.9 | ±1.9 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.7 | ±4.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 190 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 286 | ±0.4 % |
| S3Scan | hardwoodLargeBloomLookup | 95.9 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 367 | ±1.9 % |
| S3Scan | hardwoodProjectedScan | 154 | ±1.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 193 | ±1.7 % |
| S3Scan | hardwoodWideFilteredScan | 269 | ±1.4 % |
