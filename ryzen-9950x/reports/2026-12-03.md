# Nightly 2026-12-03

| | |
|---|---|
| Version | 1.1.0-maina20a650-SNAPSHOT |
| Commit | [a20a650f0](https://github.com/hardwood-hq/hardwood/commit/a20a650f0cbcaf8a716f3809eeec7a1b10bae64b) |
| Run | 2026-12-03T03:00:19+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 41 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | +0.1 % | 356 ms | +0.1 % | 388.2 MiB | -0.1 % | 194.5 MiB | +10.7 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | -0.8 % | 576 ms | -0.9 % | 786.1 MiB | +0.0 % | 284.4 MiB | -0.9 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0983 ms | +0.8 % | 0.166 ms | +0.5 % | 39.5 KiB | +0.2 % | 71.8 MiB | +0.0 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.39 ms | +1.2 % | 14.8 ms | -0.0 % | 14.5 MiB | +0.8 % | 86.5 MiB | -4.9 % | 0.58 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.9 ms | +2.0 % | 37.5 ms | +0.6 % | 38.1 MiB | +0.0 % | 112.2 MiB | -0.4 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | -0.0 % | 30.8 ms | +0.6 % | 42.0 MiB | +0.0 % | 92.3 MiB | -2.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.2 ms | +0.4 % | 5.31 ms | -0.1 % | 6.8 MiB | +0.3 % | 77.9 MiB | -1.1 % | 0.48 |  |
| Filter | hardwoodRowReader[matchAll] | 8.17 ms | -0.3 % | 30.7 ms | +0.3 % | 30.8 MiB | -0.0 % | 127.1 MiB | +17.2 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | +0.1 % | 5.3 ms | -0.3 % | 6.0 MiB | +0.3 % | 75.9 MiB | -0.5 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.89 ms | +0.8 % | 14.7 ms | +0.6 % | 31.8 MiB | +0.0 % | 90.6 MiB | +3.6 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.58 ms | -0.2 % | 15 ms | +0.6 % | 31.9 MiB | +0.0 % | 87.1 MiB | +6.7 % | **0.96** |  |
| FlatScan | columnarDrain | 31.2 ms | -0.4 % | 332 ms | +1.0 % | 557.6 MiB | -0.0 % | 518.9 MiB | -2.4 % | 0.44 |  |
| FlatScan | hardwoodColumnar | 58.4 ms | +0.0 % | 341 ms | -0.0 % | 624.0 MiB | -0.0 % | 441.0 MiB | -2.3 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 90.1 ms | +3.8 % | 367 ms | +1.0 % | 312.8 MiB | +0.2 % | 872.5 MiB | +1.2 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 ms | -1.5 % | 43.6 ms | -2.9 % | 98.1 MiB | -0.0 % | 251.3 MiB | +1.7 % | 0.74 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | +0.1 % | 71.9 ms | -0.2 % | 93.7 MiB | +0.0 % | 248.1 MiB | -0.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 ms | -6.2 % | 161 ms | -5.9 % | 79.7 MiB | -0.6 % | 285.7 MiB | -0.7 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 ms | -3.6 % | 294 ms | -1.9 % | 200.0 MiB | -0.9 % | 332.5 MiB | -0.3 % | 0.73 |  |
| NarrowScan | hardwoodColumnar | 28.1 ms | +0.2 % | 203 ms | +0.2 % | 269.9 MiB | -0.0 % | 398.6 MiB | -7.0 % | 0.43 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.1 ms | -0.0 % | 221 ms | +0.0 % | 83.0 MiB | +0.1 % | 239.4 MiB | +4.8 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 521 ms | -0.6 % | 5,510 ms | -0.3 % | 6.1 GiB | +0.1 % | 308.6 MiB | +1.8 % | 0.47 |  |
| NestedScan | hardwoodRowReaderTyped | 40.1 ms | -2.9 % | 123 ms | -0.7 % | 175.2 MiB | -2.4 % | 358.1 MiB | +1.3 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.5 % | 109 ms | +0.5 % | 130.6 MiB | +0.0 % | 111.9 MiB | +0.8 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | +0.9 % | 86.4 ms | -0.0 % | 126.3 MiB | +0.0 % | 149.5 MiB | +0.6 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 278 ms | -0.3 % | 653 ms | -0.3 % | 1.1 GiB | -0.0 % | 153.6 MiB | -1.6 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.6 ms | +0.1 % | 1,185 ms | +0.2 % | 1.2 GiB | -0.0 % | 572.1 MiB | -32.5 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.1 % | 30 ms | +0.0 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85 ms | +0.0 % | 22.5 ms | -1.8 % | 7.1 MiB | +0.4 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 179 ms | -0.9 % | 245 ms | -0.3 % | 476.6 MiB | +0.1 % | 181.2 MiB | -10.6 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.2 % | 62.2 ms | +0.0 % | 106.1 MiB | +0.1 % | 137.1 MiB | +0.5 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 122 ms | -0.1 % | 213 ms | +3.5 % | 340.3 MiB | +0.1 % | 358.8 MiB | -5.8 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | -0.2 % | 66 ms | -10.8 % | 39.9 MiB | +0.3 % | 81.9 MiB | -1.9 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.41 ms | +0.4 % | 21.8 ms | +0.7 % | 28.8 MiB | +0.0 % | 92.6 MiB | +2.8 % | 0.74 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.75 ms | +0.3 % | 23.3 ms | +0.4 % | 24.2 MiB | -0.2 % | 94.3 MiB | -3.5 % | **0.84** |  |
| WideScan | hardwoodColumnar | 101 ms | -0.6 % | 207 ms | -0.4 % | 227.8 MiB | +0.2 % | 288.9 MiB | -0.7 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms | -0.4 % | 94.3 ms | -0.5 % | 83.8 MiB | +0.0 % | 142.9 MiB | +0.4 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.6 ms | +0.1 % | 123 ms | +0.2 % | 122.2 MiB | -0.0 % | 167.7 MiB | +0.9 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FlatScanBenchmark.columnarDrain: alloc_bytes -58.4 %, cpu_ms -75.3 %, wall_ms -69.3 % from 29c1af9c1 to c37196860
- **improvement** FlatScanBenchmark.hardwoodColumnar: alloc_bytes -55.7 %, cpu_ms -74.4 % from 29c1af9c1 to c37196860
- **improvement** FlatScanBenchmark.hardwoodRowReaderIndexed: cpu_ms -69.8 % from 29c1af9c1 to c37196860
- **improvement** FloatEncodingBenchmark.hardwoodRead[ZSTD][BYTE_STREAM_SPLIT]: wall_ms -54.2 % from 29c1af9c1 to c37196860
- **improvement** NullableScanBenchmark.hardwoodColumns[10]: alloc_bytes -52.4 %, cpu_ms -36.1 %, wall_ms -33.1 % from 29c1af9c1 to 0aa844047
- **improvement** TimeWindowBenchmark.hardwoodColumnFiltered[last25pct]: cpu_ms -55.1 % from fe06a5d09 to 29c1af9c1
- **improvement** WideScanBenchmark.hardwoodColumnar: cpu_ms -89.4 % from fe06a5d09 to 0aa844047
