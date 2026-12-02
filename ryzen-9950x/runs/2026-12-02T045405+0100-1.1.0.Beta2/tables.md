| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 288 | ±1.1 % |
| OneBrc | hardwoodColumnSplits | 157 | ±0.2 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 73.2 | ±0.7 % |
| BinaryScan | hardwoodRowStrings | 225 | ±0.5 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.017 | ±1.3 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 6.43 | ±0.8 % |
| DictionaryFilter | hardwoodRowLtWide | 16.4 | ±0.9 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 17.9 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 252 | ±0.4 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 5.12 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 1.26 | ±0.8 % |
| Filter | hardwoodRowReader[matchAll] | 8.31 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 1.61 | ±0.2 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 4.31 | ±3.4 % |
| FixedSizeListScan | rowFast[768] | 5.29 | ±1.6 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 81.5 | ±0.6 % |
| FlatScan | hardwoodColumnar | 105 | ±0.4 % |
| FlatScan | hardwoodRowReaderIndexed | 125 | ±0.1 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 45.1 | ±0.1 % |
| NarrowScan | hardwoodRowReaderIndexed | 57.8 | ±0.0 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 49.3 | ±0.4 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 948 | ±0.1 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 17.8 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 27.4 | ±0.3 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 364 | ±0.1 % |
| S3Scan | hardwoodLargeBloomLookup | 307 | ±0.2 % |
| S3Scan | hardwoodMultiFileScan | 1,272 | ±0.3 % |
| S3Scan | hardwoodProjectedScan | 241 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 257 | ±0.3 % |
| S3Scan | hardwoodWideFilteredScan | 982 | ±0.1 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 592 (bimodal) | ±3.2 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.83 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 6.20 | ±0.2 % |
| Benchmark | Contender | 1.1.0.Beta2 ms | 1.1.0.Beta2 spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 66.6 | ±1.5 % |
| Write | hardwoodRow[ZSTD] | 103 | ±3.4 % |
