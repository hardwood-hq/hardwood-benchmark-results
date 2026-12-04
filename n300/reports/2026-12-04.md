# Nightly 2026-12-04

| | |
|---|---|
| Version | 1.1.0-mainc44bfa9-SNAPSHOT |
| Commit | [c44bfa9db](https://github.com/hardwood-hq/hardwood/commit/c44bfa9dbb3c7fc59dbc725776c12a3a2a343275) |
| Run | 2026-12-04T03:01:29+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 47 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 214 ms | -1.4 % | 1,588 ms | -2.0 % | 369.9 MiB | +0.0 % | 154.0 MiB | -8.7 % | 0.56 |  |
| BinaryScan | hardwoodRowStrings | 1,011 ms | +0.9 % | 2,460 ms | -1.4 % | 767.7 MiB | -0.1 % | 291.5 MiB | +0.4 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.402 ms | -0.2 % | 0.642 ms | +0.7 % | 39.4 KiB | +0.3 % | 71.9 MiB | +0.3 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.0 % | 52.6 ms | +0.3 % | 11.5 MiB | -0.5 % | 81.5 MiB | -3.4 % | 0.42 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.5 ms | -0.2 % | 134 ms | -4.9 % | 33.3 MiB | +1.2 % | 102.6 MiB | +2.0 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 17.7 ms | +0.7 % | 90.5 ms | +0.8 % | 40.7 MiB | -0.0 % | 85.0 MiB | +0.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.92 ms | -7.6 % | 21.2 ms | +4.5 % | 6.0 MiB | -0.7 % | 74.3 MiB | -2.9 % | 0.35 |  |
| Filter | hardwoodRowReader[matchAll] | 36.3 ms | -6.3 % | 98.2 ms | -5.3 % | 29.6 MiB | +0.0 % | 82.8 MiB | +9.5 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 6.12 ms | +2.0 % | 20.2 ms | +1.2 % | 5.4 MiB | -0.0 % | 74.8 MiB | -0.5 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.3 ms | -0.4 % | 49.9 ms | -0.7 % | 31.8 MiB | -0.0 % | 74.7 MiB | -0.5 % | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.3 % | 54.3 ms | +0.4 % | 31.9 MiB | -0.0 % | 92.6 MiB | +2.2 % | **0.95** |  |
| FlatScan | columnarDrain | 139 ms | +0.2 % | 894 ms | -0.1 % | 541.5 MiB | +0.1 % | 488.4 MiB | +0.3 % | 0.42 |  |
| FlatScan | hardwoodColumnar | 268 ms | +0.0 % | 1,072 ms | +0.5 % | 609.5 MiB | +0.1 % | 404.5 MiB | +1.3 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 419 ms | -3.6 % | 1,130 ms | -0.9 % | 293.6 MiB | -0.3 % | 587.4 MiB | -66.3 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.5 ms | +0.2 % | 149 ms | +1.9 % | 97.3 MiB | -0.0 % | 189.1 MiB | +2.7 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.6 ms | -0.7 % | 276 ms | -1.1 % | 99.3 MiB | -0.0 % | 216.6 MiB | +1.0 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 ms | -8.4 % | 607 ms | -6.3 % | 74.3 MiB | -0.3 % | 212.2 MiB | -2.1 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 ms | -2.1 % | 1,252 ms | -0.9 % | 170.3 MiB | -0.3 % | 253.9 MiB | +1.1 % | 0.79 |  |
| NarrowScan | hardwoodColumnar | 93.7 ms | +2.2 % | 538 ms | +0.3 % | 268.6 MiB | -0.0 % | 153.6 MiB | +0.3 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 170 ms | -1.2 % | 568 ms | +0.0 % | 80.4 MiB | -0.1 % | 257.6 MiB | -8.2 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,707 ms | -0.4 % | 18,980 ms | -0.4 % | 6.0 GiB | -0.0 % | 222.7 MiB | -1.7 % | 0.32 |  |
| NestedScan | hardwoodRowReaderTyped | 160 ms | -1.4 % | 390 ms | -3.7 % | 163.9 MiB | -9.4 % | 804.1 MiB | +4.8 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 53.2 ms | -0.2 % | 363 ms | +0.1 % | 126.9 MiB | +0.1 % | 85.7 MiB | -1.7 % | 0.74 | bimodal |
| NullableScan | hardwoodColumns[50] | 45.3 ms | -0.2 % | 304 ms | +9.6 % | 123.8 MiB | +0.0 % | 101.1 MiB | +1.6 % | **0.86** | not settled |
| OneBrc | hardwoodColumnIds | 1,314 ms | +0.1 % | 2,530 ms | +0.3 % | 1.1 GiB | -0.0 % | 147.6 MiB | +2.4 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 494 ms | -0.4 % | 3,596 ms | -0.1 % | 1.1 GiB | +0.0 % | 687.8 MiB | +2.9 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 307 ms | -0.2 % | 118 ms | +4.4 % | 21.6 MiB | +0.1 % | 73.1 MiB | -0.0 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 113 ms | +2.4 % | 51 ms | -7.3 % | 7.2 MiB | +0.2 % | 74.3 MiB | +1.2 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 521 ms | +7.4 % | 1,100 ms | +4.1 % | 468.0 MiB | +0.0 % | 199.1 MiB | +2.8 % | 0.23 |  |
| S3Scan | hardwoodProjectedScan | 174 ms | -0.8 % | 267 ms | -0.6 % | 105.8 MiB | +0.2 % | 125.9 MiB | -6.1 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 244 ms | -0.6 % | 668 ms | -6.9 % | 315.9 MiB | -14.8 % | 303.6 MiB | -13.1 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 308 ms | -0.8 % | 358 ms | +2.9 % | 39.6 MiB | -0.6 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.1 ms | -3.4 % | 72.7 ms | -1.3 % | 27.6 MiB | -0.0 % | 84.2 MiB | +2.3 % | 0.62 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.7 ms | +0.6 % | 88.4 ms | +1.2 % | 22.0 MiB | -0.0 % | 94.6 MiB | +3.8 % | **0.82** |  |
| WideScan | hardwoodColumnar | 346 ms | -0.9 % | 573 ms | -2.3 % | 229.4 MiB | -0.4 % | 505.4 MiB | +3.2 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 101 ms | -1.0 % | 405 ms | -1.3 % | 81.5 MiB | -0.1 % | 138.4 MiB | -0.1 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 279 ms | +0.1 % | 600 ms | +0.4 % | 119.7 MiB | +0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodRowReader[matchAll]: cpu_ms -5.8 %, wall_ms -6.9 % from a20a650f0 to c44bfa9db
- **improvement** FlatScanBenchmark.hardwoodRowReaderIndexed: wall_ms -39.9 % from fe06a5d09 to 29c1af9c1
