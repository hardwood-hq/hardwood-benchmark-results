# Nightly 2026-12-02

| | |
|---|---|
| Version | 1.1.0-main26bfc12-SNAPSHOT |
| Commit | [26bfc1275](https://github.com/hardwood-hq/hardwood/commit/26bfc1275e6795f1e44e89f302e75e2149ca14b0) |
| Run | 2026-12-02T03:01:28+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 66 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 216 ms | -1.2 % | 1,616 ms | -1.3 % | 370.1 MiB | +0.1 % | 227.6 MiB | +37.5 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,004 ms | +0.4 % | 2,470 ms | -1.8 % | 767.6 MiB | -0.1 % | 290.6 MiB | -0.9 % | **0.95** |  |
| BloomFilter | hardwoodBloom[absent] | 0.402 ms | -0.1 % | 0.632 ms | -1.1 % | 39.2 KiB | -3.6 % | 72.0 MiB | +0.7 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 9.78 ms | -3.1 % | 52.2 ms | -0.4 % | 11.5 MiB | -1.5 % | 79.1 MiB | -6.2 % | 0.46 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.6 ms | +0.4 % | 138 ms | -3.2 % | 32.9 MiB | -0.0 % | 107.1 MiB | +10.5 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.6 ms | +0.4 % | 90 ms | +1.2 % | 40.7 MiB | +0.0 % | 84.8 MiB | +0.4 % | **0.80** |  |
| Filter | hardwoodDefault[selective] | 5.01 ms | -5.0 % | 20.5 ms | +1.2 % | 6.0 MiB | -0.3 % | 76.6 MiB | +0.3 % | 0.41 |  |
| Filter | hardwoodRowReader[matchAll] | 38.6 ms | -0.5 % | 103 ms | -0.6 % | 29.6 MiB | +0.1 % | 75.5 MiB | -0.4 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.04 ms | -0.2 % | 20.4 ms | +1.6 % | 5.4 MiB | -0.0 % | 77.5 MiB | +3.3 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | +0.2 % | 50.7 ms | +1.0 % | 31.8 MiB | -0.0 % | 75.1 MiB | -21.1 % | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.5 ms | -0.5 % | 53.8 ms | -1.6 % | 31.9 MiB | -0.0 % | 90.1 MiB | -1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 138 ms | -6.7 % | 884 ms | -3.0 % | 540.7 MiB | -0.2 % | 505.2 MiB | +9.1 % | 0.42 |  |
| FlatScan | hardwoodColumnar | 267 ms | -2.3 % | 1,068 ms | -1.3 % | 608.4 MiB | -0.1 % | 399.2 MiB | +2.7 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 438 ms | +0.4 % | 1,140 ms | -2.3 % | 293.7 MiB | -0.6 % | 1.7 GiB | -9.3 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.6 ms | +0.5 % | 153 ms | +5.5 % | 97.3 MiB | -0.1 % | 184.0 MiB | -0.4 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 ms | -12.7 % | 279 ms | -16.1 % | 99.3 MiB | -0.0 % | 225.0 MiB | +6.4 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 108 ms | +0.4 % | 646 ms | -0.9 % | 74.5 MiB | +0.0 % | 213.0 MiB | -2.6 % | 0.75 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 202 ms | +0.9 % | 1,278 ms | +1.0 % | 170.9 MiB | +0.0 % | 251.2 MiB | -0.1 % | 0.76 |  |
| NarrowScan | hardwoodColumnar | 94.5 ms | +3.8 % | 538 ms | +0.7 % | 268.6 MiB | +0.0 % | 185.1 MiB | +19.0 % | 0.68 |  |
| NarrowScan | hardwoodRowReaderIndexed | 171 ms | -0.5 % | 567 ms | -0.6 % | 80.6 MiB | +0.1 % | 280.6 MiB | +2.7 % | **0.88** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,637 ms | -6.6 % | 18,320 ms | -8.6 % | 6.0 GiB | -0.0 % | 211.2 MiB | -6.8 % | 0.32 |  |
| NestedScan | hardwoodRowReaderTyped | 159 ms | -2.5 % | 409 ms | +1.4 % | 172.8 MiB | -4.4 % | 781.1 MiB | +1.5 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 53 ms | -25.2 % | 362 ms | -29.2 % | 126.8 MiB | +0.0 % | 87.7 MiB | -0.4 % | 0.74 |  |
| NullableScan | hardwoodColumns[50] | 45.4 ms | -33.0 % | 277 ms | -41.6 % | 123.8 MiB | +0.0 % | 100.8 MiB | +11.0 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,306 ms | -0.6 % | 2,530 ms | +0.5 % | 1.1 GiB | -0.0 % | 149.1 MiB | +3.6 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | -1.3 % | 3,590 ms | -0.7 % | 1.1 GiB | -0.0 % | 812.9 MiB | +21.6 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 307 ms | -0.2 % | 110 ms | -12.0 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 111 ms | -0.2 % | 51 ms | -3.8 % | 7.2 MiB | +0.3 % | 73.8 MiB | +0.6 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 474 ms | -3.1 % | 1,057 ms | -1.6 % | 468.6 MiB | +0.1 % | 199.1 MiB | +5.3 % | 0.25 |  |
| S3Scan | hardwoodProjectedScan | 174 ms | -1.0 % | 273 ms | +4.1 % | 105.2 MiB | -0.5 % | 150.9 MiB | +13.8 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 246 ms | -0.9 % | 664 ms | -4.8 % | 316.0 MiB | -8.0 % | 349.5 MiB | -3.3 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 312 ms | +0.8 % | 342 ms | -2.5 % | 39.8 MiB | -0.1 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.8 ms | +1.6 % | 74.6 ms | +1.6 % | 27.6 MiB | -0.0 % | 82.2 MiB | -2.6 % | 0.65 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | +0.3 % | 86.8 ms | -0.8 % | 22.0 MiB | +0.1 % | 89.3 MiB | +1.3 % | **0.82** |  |
| WideScan | hardwoodColumnar | 349 ms | -1.6 % | 587 ms | -13.1 % | 229.1 MiB | -1.5 % | 489.9 MiB | +10.2 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 101 ms | -1.4 % | 410 ms | +0.0 % | 81.6 MiB | +0.0 % | 140.2 MiB | +0.6 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 280 ms | +4.9 % | 602 ms | +0.8 % | 119.7 MiB | +0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** FloatEncodingBenchmark.hardwoodRead[ZSTD][ALP]: cpu_ms +6.3 % from eda83ff35 to 26bfc1275; side by side cpu_ms +0.6 %
