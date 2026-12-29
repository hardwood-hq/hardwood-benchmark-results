| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.6 % |
| Filter | hardwoodRowReader[matchAll] | 8.20 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.27 | ±1.4 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.75 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.5 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.19 | ±0.9 % |
| DictionaryFilter | hardwoodRowLtWide | 10.8 | ±3.0 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 273 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.9 | ±1.3 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.4 % |
| BinaryScan | hardwoodRowStrings | 221 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.1 % |
| NullableScan | hardwoodColumns[50] | 12.2 | ±1.4 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.00 | ±0.1 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.20 | ±0.4 % |
| MixedRead | hardwoodColumnIdTags | 6.14 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 16.1 | ±1.3 % |
| MixedRead | hardwoodRowIdCity | 8.59 | ±0.3 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.24 | ±0.6 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±1.3 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 | ±1.4 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 97.9 | ±0.6 % |
| NestedScan | hardwoodRowReaderTyped | 92.0 | ±1.9 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 503 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.2 | ±0.1 % |
| FlatScan | hardwoodColumnar | 54.4 | ±1.0 % |
| FlatScan | hardwoodRowReaderIndexed | 85.0 | ±0.0 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.2 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.5 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 106 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.89 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 4.58 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.5 | ±0.7 % |
| Write | hardwoodColumnar[ZSTD] | 20.4 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 49.8 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.06 | ±0.8 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.0 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.0 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 82.1 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 164 | ±0.4 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±0.2 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.2 % |
