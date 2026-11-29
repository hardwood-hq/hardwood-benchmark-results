| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.3 % |
| Filter | hardwoodDefault[selective] | 5.36 | ±3.5 % |
| Filter | hardwoodRowReader[matchAll] | 38.8 | ±0.5 % |
| Filter | hardwoodRowReader[selective] | 6.00 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.399 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 | ±0.7 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±1.1 % |
| DictionaryFilter | hardwoodRowLtWide | 41.9 | ±3.1 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,308 | ±0.4 % |
| OneBrc | hardwoodColumnSplits | 495 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 219 | ±1.0 % |
| BinaryScan | hardwoodRowStrings | 992 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 165 | ±1.0 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,707 (bimodal) | ±2.6 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 147 | ±0.8 % |
| FlatScan | hardwoodColumnar | 273 | ±0.8 % |
| FlatScan | hardwoodRowReaderIndexed | 439 | ±1.7 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 90.6 | ±1.6 % |
| NarrowScan | hardwoodRowReaderIndexed | 172 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 362 | ±0.8 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.4 | ±0.1 % |
| FixedSizeListScan | rowFast[768] | 19.6 | ±0.1 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 102 | ±0.7 % |
| Write | hardwoodRow[ZSTD] | 266 | ±3.9 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.5 | ±1.4 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 69.7 | ±0.8 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 107 | ±0.9 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 201 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main4816251-SNAPSHOT ms | 1.1.0-main4816251-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 308 | ±0.4 % |
| S3Scan | hardwoodLargeBloomLookup | 112 | ±1.6 % |
| S3Scan | hardwoodMultiFileScan | 493 | ±6.3 % |
| S3Scan | hardwoodProjectedScan | 175 | ±1.6 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 250 | ±1.9 % |
| S3Scan | hardwoodWideFilteredScan | 315 | ±1.6 % |
