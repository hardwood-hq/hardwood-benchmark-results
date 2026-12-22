| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 4.66 | ±2.4 % |
| Filter | hardwoodRowReader[matchAll] | 37.1 | ±0.0 % |
| Filter | hardwoodRowReader[selective] | 6.01 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.399 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 43.9 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,305 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 491 (not settled) | ±0.1 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 218 | ±0.6 % |
| BinaryScan | hardwoodRowStrings | 994 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.1 | ±0.6 % |
| NullableScan | hardwoodColumns[50] | 44.9 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.2 | ±0.8 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.7 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 26.1 | ±0.7 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.7 | ±1.2 % |
| MixedRead | hardwoodRowIdCity | 39.9 | ±0.0 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 134 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 371 | ±2.2 % |
| NestedScan | hardwoodRowReaderTyped | 391 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,489 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 130 | ±2.0 % |
| FlatScan | hardwoodColumnar | 252 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 380 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.9 | ±2.0 % |
| NarrowScan | hardwoodRowReaderIndexed | 169 | ±0.7 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 348 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 263 | ±0.5 % |
| Write | hardwoodColumnar[ZSTD] | 96.0 | ±0.9 % |
| Write | hardwoodRow[ZSTD] | 231 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.4 | ±0.9 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.1 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 97.1 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 194 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 310 | ±0.6 % |
| S3Scan | hardwoodLargeBloomLookup | 111 | ±1.5 % |
| S3Scan | hardwoodMultiFileScan | 504 | ±3.1 % |
| S3Scan | hardwoodProjectedScan | 177 | ±1.0 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 250 | ±3.1 % |
| S3Scan | hardwoodWideFilteredScan | 310 | ±0.6 % |
