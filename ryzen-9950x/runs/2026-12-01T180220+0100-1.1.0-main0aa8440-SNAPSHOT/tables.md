| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±1.8 % |
| Filter | hardwoodDefault[selective] | 1.14 (bimodal) | ±4.1 % |
| Filter | hardwoodRowReader[matchAll] | 8.19 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.28 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.097 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.40 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.35 | ±0.8 % |
| DictionaryFilter | hardwoodRowLtWide | 10.8 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 279 | ±1.3 % |
| OneBrc | hardwoodColumnSplits | 83.5 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.4 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 224 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.5 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 42.1 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 529 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.4 | ±0.4 % |
| FlatScan | hardwoodColumnar | 58.3 | ±0.8 % |
| FlatScan | hardwoodRowReaderIndexed | 86.7 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.1 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.0 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 102 | ±2.0 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.85 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 4.57 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.5 | ±0.1 % |
| Write | hardwoodRow[ZSTD] | 55.6 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.18 | ±1.0 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.5 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.9 | ±0.4 % |
| Benchmark | Contender | 1.1.0-main0aa8440-SNAPSHOT ms | 1.1.0-main0aa8440-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 270 | ±0.0 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.3 % |
| S3Scan | hardwoodMultiFileScan | 181 | ±1.3 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 | ±0.5 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.2 % |
