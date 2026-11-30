| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| Filter | hardwoodDefault[matchAll] | 17.5 | ±0.4 % |
| Filter | hardwoodDefault[selective] | 5.32 | ±2.4 % |
| Filter | hardwoodRowReader[matchAll] | 38.7 | ±0.2 % |
| Filter | hardwoodRowReader[selective] | 5.99 | ±1.6 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| BloomFilter | hardwoodBloom[absent] | 0.409 | ±1.2 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.6 | ±0.3 % |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| DictionaryFilter | hardwoodRowIn | 10.1 | ±0.4 % |
| DictionaryFilter | hardwoodRowLtWide | 43.8 | ±1.8 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| OneBrc | hardwoodColumnIds | 1,313 | ±0.3 % |
| OneBrc | hardwoodColumnSplits | 499 | ±0.9 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| BinaryScan | hardwoodColumnViews | 219 | ±0.6 % |
| BinaryScan | hardwoodRowStrings | 1,002 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| NullableScan | hardwoodColumns[10] | 88.2 | ±0.3 % |
| NullableScan | hardwoodColumns[50] | 90.3 | ±1.1 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| NestedScan | hardwoodRowReaderTyped | 164 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| NestedColumnScan | hardwoodColumnReaders | 2,830 | ±1.3 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| FlatScan | columnarDrain | 149 | ±0.3 % |
| FlatScan | hardwoodColumnar | 275 | ±1.0 % |
| FlatScan | hardwoodRowReaderIndexed | 434 | ±0.6 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| NarrowScan | hardwoodColumnar | 90.3 | ±1.2 % |
| NarrowScan | hardwoodRowReaderIndexed | 173 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| WideScan | hardwoodColumnar | 352 | ±2.3 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| FixedSizeListScan | columnFast[768] | 12.3 | ±0.4 % |
| FixedSizeListScan | rowFast[768] | 19.5 | ±0.2 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| Write | hardwoodColumnar[ZSTD] | 103 | ±1.1 % |
| Write | hardwoodRow[ZSTD] | 268 | ±1.4 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.4 | ±0.6 % |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 | ±1.0 % |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 108 | ±3.2 % |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 199 | ±0.5 % |
| Benchmark | Contender | 1.1.0-main58e1b53-SNAPSHOT ms | 1.1.0-main58e1b53-SNAPSHOT spread |
|---|---|---:|---:|
| S3Scan | hardwoodFixedSizeBloomLookup | 308 | ±0.3 % |
| S3Scan | hardwoodLargeBloomLookup | 110 | ±1.4 % |
| S3Scan | hardwoodMultiFileScan | 485 | ±3.8 % |
| S3Scan | hardwoodProjectedScan | 176 | ±0.7 % |
| S3Scan | hardwoodRemoteBesideWideRemote | 246 | ±3.4 % |
| S3Scan | hardwoodWideFilteredScan | 308 | ±1.1 % |
