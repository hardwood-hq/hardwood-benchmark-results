| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 279 | ±0.9 % |
| OneBrc | hardwoodColumnSplits | 83.5 | ±0.1 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.4 | ±0.5 % |
| BinaryScan | hardwoodRowStrings | 224 | ±0.7 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.8 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.38 | ±0.9 % |
| DictionaryFilter | hardwoodRowLtWide | 10.8 | ±2.1 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.19 | ±0.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 10.2 | ±0.4 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.8 | ±0.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 31.5 | ±0.4 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.86 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 1.15 | ±2.5 % |
| Filter | hardwoodRowReader[matchAll] | 8.19 | ±0.4 % |
| Filter | hardwoodRowReader[selective] | 1.37 | ±0.3 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.88 | ±0.3 % |
| FixedSizeListScan | rowFast[768] | 4.60 | ±0.5 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 32.7 | ±0.4 % |
| FlatScan | hardwoodColumnar | 58.4 | ±0.5 % |
| FlatScan | hardwoodRowReaderIndexed | 88.9 | ±1.2 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 27.8 | ±0.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.2 | ±0.2 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 40.5 | ±1.1 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 529 | ±1.3 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.3 (bimodal) | ±3.8 % |
| NullableScan | hardwoodColumns[50] | 14.5 | ±3.1 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.2 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 180 | ±1.3 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.3 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 | ±0.9 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.2 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 6,756 (bimodal) | ±6.2 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.41 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.89 (bimodal) | ±3.0 % |
| Benchmark | Contender | 1.1.0.CR1 ms | 1.1.0.CR1 spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.6 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 60.9 | ±0.4 % |
