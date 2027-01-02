| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 19.1 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.92 | ±0.5 % |
| Filter | hardwoodRowReader[matchAll] | 38.9 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.20 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.406 | ±1.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.8 | ±0.4 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.0 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 111 | ±2.2 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.0 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 39.1 (not settled) | ±1.9 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,304 (not settled) | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 490 (not settled) | ±0.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 242 | ±0.7 % |
| BinaryScan | hardwoodRowStrings | 1,007 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 50.4 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 45.7 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 13.6 | ±0.2 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.4 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 25.3 | ±1.1 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 56.3 | ±0.5 % |
| MixedRead | hardwoodRowIdCity | 43.0 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 38.5 | ±0.3 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 96.9 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 372 | ±0.3 % |
| NestedScan | hardwoodRowReaderTyped | 331 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,488 | ±1.0 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 117 | ±0.9 % |
| FlatScan | hardwoodColumnar | 236 | ±0.3 % |
| FlatScan | hardwoodRowReaderIndexed | 359 | ±2.7 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 86.6 | ±0.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 164 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 183 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 252 | ±1.2 % |
| Write | hardwoodColumnar[ZSTD] | 93.7 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 224 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.2 | ±0.5 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 96.8 | ±0.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 177 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 288 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 95.4 | ±0.6 % |
| S3Scan | hardwoodMultiFileScan | 357 | ±1.6 % |
| S3Scan | hardwoodProjectedScan | 153 | ±1.4 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 193 | ±2.1 % |
| S3Scan | hardwoodWideFilteredScan | 273 | ±0.7 % |
