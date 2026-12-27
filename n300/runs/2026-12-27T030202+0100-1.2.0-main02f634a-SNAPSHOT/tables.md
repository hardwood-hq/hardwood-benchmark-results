| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.6 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.87 | ±2.5 % |
| Filter | hardwoodRowReader[matchAll] | 37.3 | ±0.4 % |
| Filter | hardwoodRowReader[selective] | 6.14 | ±1.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.426 | ±2.4 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 (not settled) | ±0.6 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.9 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 126 | ±6.0 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 9.94 | ±1.6 % |
| DictionaryFilter | hardwoodRowLtWide | 42.1 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,308 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 491 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 219 | ±1.0 % |
| BinaryScan | hardwoodRowStrings | 1,007 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 49.3 | ±0.4 % |
| NullableScan | hardwoodColumns[50] | 45.0 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.3 | ±0.8 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 25.9 | ±2.6 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.5 | ±1.4 % |
| MixedRead | hardwoodRowIdCity | 41.4 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 37.0 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.3 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 372 | ±0.5 % |
| NestedScan | hardwoodRowReaderTyped | 336 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,528 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 132 | ±0.7 % |
| FlatScan | hardwoodColumnar | 257 | ±0.3 % |
| FlatScan | hardwoodRowReaderIndexed | 396 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 94.9 | ±2.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 172 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 365 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.8 | ±0.7 % |
| FixedSizeListScan | rowFast[768] | 19.9 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 250 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 94.7 | ±0.9 % |
| Write | hardwoodRow[ZSTD] | 224 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.6 | ±0.2 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 185 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main02f634a-SNAPSHOT ms | 1.2.0-main02f634a-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 286 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 95.8 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 367 | ±1.9 % |
| S3Scan | hardwoodProjectedScan | 155 | ±0.8 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 190 | ±2.5 % |
| S3Scan | hardwoodWideFilteredScan | 272 | ±0.7 % |
