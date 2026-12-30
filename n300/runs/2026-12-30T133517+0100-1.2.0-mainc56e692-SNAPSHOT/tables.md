| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 4.76 | ±2.2 % |
| Filter | hardwoodRowReader[matchAll] | 36.8 | ±0.0 % |
| Filter | hardwoodRowReader[selective] | 5.63 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.401 | ±3.1 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 | ±0.8 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 125 | ±7.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 9.86 | ±2.3 % |
| DictionaryFilter | hardwoodRowLtWide | 43.8 | ±3.0 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,309 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 493 | ±0.3 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 220 | ±1.3 % |
| BinaryScan | hardwoodRowStrings | 1,007 | ±1.3 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.9 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 45.1 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.3 | ±0.4 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 25.9 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.0 | ±0.4 % |
| MixedRead | hardwoodRowIdCity | 41.1 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.6 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.1 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.5 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 372 | ±0.5 % |
| NestedScan | hardwoodRowReaderTyped | 335 | ±0.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,498 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 136 | ±0.2 % |
| FlatScan | hardwoodColumnar | 253 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 373 | ±0.8 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 95.6 | ±0.7 % |
| NarrowScan | hardwoodRowReaderIndexed | 166 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 337 | ±2.6 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.8 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 19.9 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 253 | ±0.7 % |
| Write | hardwoodColumnar[ZSTD] | 94.6 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 223 | ±0.7 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.4 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 | ±1.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 183 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mainc56e692-SNAPSHOT ms | 1.2.0-mainc56e692-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 287 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 95.9 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 368 | ±1.4 % |
| S3Scan | hardwoodProjectedScan | 152 | ±0.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 191 | ±4.6 % |
| S3Scan | hardwoodWideFilteredScan | 272 | ±0.8 % |
