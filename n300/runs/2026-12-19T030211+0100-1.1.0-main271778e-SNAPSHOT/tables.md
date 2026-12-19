| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.3 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.70 | ±2.3 % |
| Filter | hardwoodRowReader[matchAll] | 37.2 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 5.99 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.399 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.1 | ±1.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.7 % |
| DictionaryFilter | hardwoodRowLtWide | 44.2 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,305 | ±0.5 % |
| OneBrc | hardwoodColumnSplits | 490 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 220 | ±1.4 % |
| BinaryScan | hardwoodRowStrings | 995 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.8 | ±0.4 % |
| NullableScan | hardwoodColumns[50] | 45.4 (not settled) | ±0.5 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.8 | ±0.5 % |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 | ±0.6 % |
| MixedRead | hardwoodColumnIdTags | 25.6 | ±2.9 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.8 | ±0.3 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 133 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 392 | ±0.2 % |
| NestedScan | hardwoodRowReaderTyped | 416 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,499 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 132 | ±0.3 % |
| FlatScan | hardwoodColumnar | 254 | ±0.2 % |
| FlatScan | hardwoodRowReaderIndexed | 397 | ±2.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.4 | ±1.8 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 353 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.6 % |
| FixedSizeListScan | rowFast[768] | 19.7 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 273 | ±1.2 % |
| Write | hardwoodColumnar[ZSTD] | 96.8 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 238 (not settled) | ±0.4 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.8 | ±2.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 | ±1.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.7 | ±2.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 197 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main271778e-SNAPSHOT ms | 1.1.0-main271778e-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 310 | ±0.7 % |
| S3Scan | hardwoodLargeBloomLookup | 113 | ±1.2 % |
| S3Scan | hardwoodMultiFileScan | 465 | ±7.1 % |
| S3Scan | hardwoodProjectedScan | 175 | ±0.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 241 | ±0.3 % |
| S3Scan | hardwoodWideFilteredScan | 309 | ±0.3 % |
