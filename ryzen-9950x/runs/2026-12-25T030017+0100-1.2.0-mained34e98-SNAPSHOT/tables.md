| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.1 % |
| Filter | hardwoodDefault[selective] | 1.03 | ±0.6 % |
| Filter | hardwoodRowReader[matchAll] | 8.16 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.26 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.9 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| ScatteredFilter | hardwoodColumns | 19.5 | ±1.1 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.21 | ±0.9 % |
| DictionaryFilter | hardwoodRowLtWide | 10.7 | ±1.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 274 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.7 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.7 | ±0.2 % |
| BinaryScan | hardwoodRowStrings | 220 | ±0.2 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.6 | ±0.4 % |
| NullableScan | hardwoodColumns[50] | 12.1 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| MixedRead | hardwoodColumnIdCity | 2.99 | ±0.6 % |
| MixedRead | hardwoodColumnIdCityFiltered | 5.16 | ±0.3 % |
| MixedRead | hardwoodColumnIdTags | 6.10 | ±0.3 % |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.6 | ±3.3 % |
| MixedRead | hardwoodRowIdCity | 8.61 | ±0.2 % |
| MixedRead | hardwoodRowIdCityFiltered | 9.29 | ±0.7 % |
| MixedRead | hardwoodRowIdTags | 37.5 | ±0.6 % |
| MixedRead | hardwoodRowIdTagsFiltered | 29.1 | ±1.1 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderGeneric | 98.8 | ±2.3 % |
| NestedScan | hardwoodRowReaderTyped | 91.7 | ±1.5 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 501 | ±0.5 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 30.0 | ±0.2 % |
| FlatScan | hardwoodColumnar | 54.4 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 85.6 | ±0.1 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.9 | ±0.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.5 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 105 (bimodal) | ±3.3 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.87 | ±0.5 % |
| FixedSizeListScan | rowFast[768] | 4.63 | ±0.8 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnarTaxi[ZSTD] | 65.3 | ±1.4 % |
| Write | hardwoodColumnar[ZSTD] | 20.3 | ±0.8 % |
| Write | hardwoodRow[ZSTD] | 54.2 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.50 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.0 | ±0.7 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.2 | ±0.4 % |
| Benchmark | Contender | 1.2.0-mained34e98-SNAPSHOT ms | 1.2.0-mained34e98-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 265 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 81.7 | ±0.1 % |
| S3Scan | hardwoodMultiFileScan | 163 | ±0.4 % |
| S3Scan | hardwoodProjectedScan | 112 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 | ±0.2 % |
| S3Scan | hardwoodWideFilteredScan | 205 | ±0.3 % |
