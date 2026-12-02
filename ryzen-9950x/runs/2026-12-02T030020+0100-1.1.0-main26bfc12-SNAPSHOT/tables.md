| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 4.87 | ±0.2 % |
| Filter | hardwoodDefault[selective] | 1.19 | ±2.3 % |
| Filter | hardwoodRowReader[matchAll] | 8.20 | ±0.1 % |
| Filter | hardwoodRowReader[selective] | 1.26 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.098 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.41 | ±0.2 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 2.37 | ±1.1 % |
| DictionaryFilter | hardwoodRowLtWide | 10.6 | ±0.3 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 279 | ±0.2 % |
| OneBrc | hardwoodColumnSplits | 83.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 39.6 | ±0.3 % |
| BinaryScan | hardwoodRowStrings | 224 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 12.5 | ±0.2 % |
| NullableScan | hardwoodColumns[50] | 12.0 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 40.5 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 520 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 31.3 | ±0.5 % |
| FlatScan | hardwoodColumnar | 58.5 | ±0.6 % |
| FlatScan | hardwoodRowReaderIndexed | 86.8 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 28.0 | ±0.3 % |
| NarrowScan | hardwoodRowReaderIndexed | 42.1 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 100 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 2.88 | ±0.6 % |
| FixedSizeListScan | rowFast[768] | 4.61 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 20.6 | ±0.2 % |
| Write | hardwoodRow[ZSTD] | 55.5 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.20 | ±0.3 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 | ±0.1 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.5 | ±1.7 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 31.1 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main26bfc12-SNAPSHOT ms | 1.1.0-main26bfc12-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 271 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 85.0 | ±0.5 % |
| S3Scan | hardwoodMultiFileScan | 180 | ±1.5 % |
| S3Scan | hardwoodProjectedScan | 115 | ±0.2 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 122 | ±1.2 % |
| S3Scan | hardwoodWideFilteredScan | 212 | ±0.4 % |
