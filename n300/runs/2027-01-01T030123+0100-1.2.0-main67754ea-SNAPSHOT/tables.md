| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.4 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 4.65 | ±3.0 % |
| Filter | hardwoodRowReader[matchAll] | 37.7 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 5.66 | ±1.5 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.400 | ±3.2 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 | ±1.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 26.9 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 125 | ±1.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.0 | ±0.2 % |
| DictionaryFilter | hardwoodRowLtWide | 41.9 | ±0.6 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,308 (not settled) | ±1.7 % |
| OneBrc | hardwoodColumnSplits | 492 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 220 | ±1.1 % |
| BinaryScan | hardwoodRowStrings | 1,012 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 48.4 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 44.5 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 12.2 | ±0.1 % |
| MixedRead | hardwoodColumnIdCityFiltered | 19.0 | ±0.2 % |
| MixedRead | hardwoodColumnIdTags | 25.9 | ±2.7 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.2 | ±1.9 % |
| MixedRead | hardwoodRowIdCity | 41.0 | ±0.1 % |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 | ±0.1 % |
| MixedRead | hardwoodRowIdTags | 131 | ±0.2 % |
| MixedRead | hardwoodRowIdTagsFiltered | 97.1 | ±0.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 369 | ±0.4 % |
| NestedScan | hardwoodRowReaderTyped | 330 (bimodal) | ±3.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,463 | ±0.2 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 131 | ±1.3 % |
| FlatScan | hardwoodColumnar | 252 | ±0.7 % |
| FlatScan | hardwoodRowReaderIndexed | 372 | ±2.2 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 91.8 | ±0.5 % |
| NarrowScan | hardwoodRowReaderIndexed | 161 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 185 | ±0.8 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.5 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.3 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 250 | ±0.4 % |
| Write | hardwoodColumnar[ZSTD] | 93.8 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 223 | ±0.4 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.5 | ±0.8 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 97.8 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 177 | ±1.1 % |
| Benchmark | Contender | 1.2.0-main67754ea-SNAPSHOT ms | 1.2.0-main67754ea-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 286 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 95.2 | ±0.8 % |
| S3Scan | hardwoodMultiFileScan | 362 | ±0.8 % |
| S3Scan | hardwoodProjectedScan | 152 (not settled) | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 194 | ±0.8 % |
| S3Scan | hardwoodWideFilteredScan | 272 | ±1.9 % |
