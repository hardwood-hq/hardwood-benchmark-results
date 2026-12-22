| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.7 % |
| Filter | hardwoodRowReader[matchAll] | 8.18 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.28 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.096 | ±1.5 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.0 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.19 | ±0.6 % |
| DictionaryFilter | hardwoodRowLtWide | 11.0 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±2.4 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.8 | ±0.0 % |
| BinaryScan | hardwoodRowStrings | 224 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.4 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.97 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.05 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 16.2 | ±1.3 % |
| MixedRead | hardwoodRowIdCity | 8.56 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.19 | ±0.5 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 98.9 | ±1.5 % |
| NestedScan | hardwoodRowReaderTyped | 102 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 497 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.0 | ±0.3 % |
| FlatScan | hardwoodColumnar | 54.5 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 85.6 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 103 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 4.59 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.6 | ±1.1 % |
| Write | hardwoodColumnar[ZSTD] | 20.2 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 53.5 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 | ±0.4 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.3 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.1 | ±1.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.3 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main6649816-SNAPSHOT ms | 1.1.0-main6649816-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 84.8 | ±0.8 % |
| S3Scan | hardwoodMultiFileScan | 182 | ±0.6 % |
| S3Scan | hardwoodProjectedScan | 116 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 | ±1.1 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.1 % |
