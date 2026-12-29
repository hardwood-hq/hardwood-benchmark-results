| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 4.78 | ±1.3 % |
| Filter | hardwoodRowReader[matchAll] | 37.4 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 6.10 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.404 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 | ±1.5 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.1 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 122 | ±8.2 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.2 | ±0.3 % |
| DictionaryFilter | hardwoodRowLtWide | 42.4 | ±2.5 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,312 | ±0.8 % |
| OneBrc | hardwoodColumnSplits | 490 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 220 | ±0.5 % |
| BinaryScan | hardwoodRowStrings | 995 | ±1.2 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.6 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 45.0 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.3 | ±0.3 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 25.9 | ±0.6 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.6 | ±0.4 % |
| MixedRead | hardwoodRowIdCity | 41.5 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 37.0 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.6 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 374 | ±0.7 % |
| NestedScan | hardwoodRowReaderTyped | 333 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,518 | ±1.6 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 133 | ±1.2 % |
| FlatScan | hardwoodColumnar | 254 | ±0.3 % |
| FlatScan | hardwoodRowReaderIndexed | 394 | ±3.0 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 97.5 | ±1.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 172 | ±0.5 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 362 | ±2.3 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.6 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 19.7 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 249 | ±0.7 % |
| Write | hardwoodColumnar[ZSTD] | 94.7 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 223 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.0 | ±1.7 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.0 | ±0.5 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 185 | ±0.9 % |
| Benchmark | Contender | 1.2.0-main4a0a5b0-SNAPSHOT ms | 1.2.0-main4a0a5b0-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 287 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 95.5 | ±0.4 % |
| S3Scan | hardwoodMultiFileScan | 365 | ±1.4 % |
| S3Scan | hardwoodProjectedScan | 154 | ±0.5 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 194 | ±0.5 % |
| S3Scan | hardwoodWideFilteredScan | 274 | ±1.0 % |
