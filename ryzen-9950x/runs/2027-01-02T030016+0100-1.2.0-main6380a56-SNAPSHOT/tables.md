| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.75 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 0.975 | ±0.3 % |
| Filter | hardwoodRowReader[matchAll] | 8.06 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.20 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.099 | ±1.7 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.21 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.67 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 17.3 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.21 | ±1.2 % |
| DictionaryFilter | hardwoodRowLtWide | 8.90 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 276 | ±0.1 % |
| OneBrc | hardwoodColumnSplits | 83.6 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.0 | ±0.1 % |
| BinaryScan | hardwoodRowStrings | 226 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.0 | ±0.6 % |
| NullableScan | hardwoodColumns[50] | 11.5 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 3.11 | ±0.6 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.50 | ±1.1 % |
| MixedRead | hardwoodColumnIdTags | 6.06 | ±0.2 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 13.6 | ±0.1 % |
| MixedRead | hardwoodRowIdCity | 9.12 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.74 | ±0.2 % |
| MixedRead | hardwoodRowIdTags | 37.8 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 96.7 | ±0.7 % |
| NestedScan | hardwoodRowReaderTyped | 90.3 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 479 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 26.6 | ±0.3 % |
| FlatScan | hardwoodColumnar | 52.2 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 78.6 | ±1.3 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 25.3 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 36.1 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 55.6 | ±0.7 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.7 % |
| FixedSizeListScan | rowFast[768] | 4.55 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 64.8 | ±1.5 % |
| Write | hardwoodColumnar[ZSTD] | 19.8 | ±0.3 % |
| Write | hardwoodRow[ZSTD] | 49.5 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 6.70 | ±0.4 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 9.32 | ±0.6 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.1 | ±1.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.4 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 81.9 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 165 | ±0.5 % |
| S3Scan | hardwoodProjectedScan | 111 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±1.1 % |
| S3Scan | hardwoodWideFilteredScan | 204 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main6380a56-SNAPSHOT ms | 1.2.0-main6380a56-SNAPSHOT spread |
|---|---|---:|---:|
| HardwoodBuild | verify | 47,267 | ±0.2 % |
