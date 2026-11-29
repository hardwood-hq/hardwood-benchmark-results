# Nightly 2026-11-29

| | |
|---|---|
| Version | 1.1.0-main4816251-SNAPSHOT |
| Commit | [481625169](https://github.com/hardwood-hq/hardwood/commit/481625169d9abe9987cc1017207d2bdcc7ad70e4) |
| Run | 2026-11-29T03:01:26+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 46 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 219 ms | -2.2 % | 1,640 ms | -1.7 % | 369.9 MiB | +0.0 % | 162.2 MiB | -5.8 % | 0.52 |  |
| BinaryScan | hardwoodRowStrings | 992 ms | -0.8 % | 2,510 ms | -1.4 % | 766.3 MiB | -0.2 % | 296.9 MiB | +1.1 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.399 ms | -0.4 % | 0.63 ms | -1.3 % | 40.6 KiB | +0.1 % | 71.5 MiB | -0.1 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.1 % | 52.2 ms | -0.2 % | 11.6 MiB | -0.2 % | 84.3 MiB | +4.8 % | 0.44 |  |
| DictionaryFilter | hardwoodRowLtWide | 41.9 ms | -4.5 % | 136 ms | -8.6 % | 33.2 MiB | +1.9 % | 90.6 MiB | -15.4 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | -1.4 % | 88.1 ms | -2.3 % | 40.7 MiB | +0.0 % | 83.5 MiB | -2.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 5.36 ms | +0.5 % | 20.3 ms | -0.7 % | 6.0 MiB | -0.0 % | 77.3 MiB | +0.5 % | 0.50 |  |
| Filter | hardwoodRowReader[matchAll] | 38.8 ms | +0.1 % | 104 ms | +0.0 % | 29.6 MiB | -0.0 % | 75.4 MiB | -2.0 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6 ms | -1.9 % | 19.9 ms | -0.6 % | 5.4 MiB | +0.1 % | 73.7 MiB | -2.2 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | -1.8 % | 50.7 ms | -1.5 % | 31.8 MiB | +0.0 % | 75.1 MiB | +0.8 % | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.8 % | 54.5 ms | -1.6 % | 31.9 MiB | +0.0 % | 90.8 MiB | -0.4 % | **0.95** |  |
| FlatScan | columnarDrain | 147 ms | -0.9 % | 899 ms | -2.8 % | 541.7 MiB | -0.0 % | 498.2 MiB | +16.0 % | 0.40 |  |
| FlatScan | hardwoodColumnar | 273 ms | -1.0 % | 1,088 ms | -0.5 % | 609.2 MiB | -0.1 % | 393.0 MiB | -0.2 % | **0.85** |  |
| FlatScan | hardwoodRowReaderIndexed | 439 ms | +1.5 % | 1,167 ms | +0.3 % | 295.2 MiB | +0.0 % | 2.0 GiB | +128.3 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.5 ms | -0.1 % | 144 ms | +0.2 % | 97.4 MiB | -0.0 % | 186.3 MiB | -0.4 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 69.7 ms | +0.2 % | 385 ms | -0.5 % | 99.3 MiB | -0.0 % | 205.9 MiB | -1.7 % | 0.24 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 107 ms | -1.6 % | 648 ms | -2.0 % | 74.5 MiB | -0.0 % | 221.5 MiB | +2.2 % | 0.74 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 201 ms | -1.1 % | 1,268 ms | -0.9 % | 170.8 MiB | +0.1 % | 253.8 MiB | +0.7 % | **0.81** |  |
| NarrowScan | hardwoodColumnar | 90.6 ms | -3.2 % | 532 ms | -1.3 % | 268.3 MiB | -0.1 % | 146.6 MiB | -12.6 % | 0.66 |  |
| NarrowScan | hardwoodRowReaderIndexed | 172 ms | +1.8 % | 567 ms | -0.9 % | 80.5 MiB | -0.1 % | 317.0 MiB | +44.0 % | **0.88** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,707 ms | -4.1 % | 19,030 ms | -5.0 % | 6.0 GiB | -0.1 % | 229.3 MiB | +2.7 % | 0.31 | bimodal |
| NestedScan | hardwoodRowReaderTyped | 165 ms | -0.4 % | 414 ms | +0.0 % | 180.8 MiB | +0.0 % | 776.6 MiB | +18.9 % | **0.95** |  |
| OneBrc | hardwoodColumnIds | 1,308 ms | -0.5 % | 2,512 ms | -0.3 % | 1.1 GiB | +0.0 % | 143.9 MiB | +0.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 495 ms | -0.7 % | 3,600 ms | -0.8 % | 1.1 GiB | +0.0 % | 668.6 MiB | +2.3 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 308 ms | +0.5 % | 138 ms | +7.8 % | 21.6 MiB | -0.3 % | 73.0 MiB | -0.2 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | -0.1 % | 58.9 ms | +3.9 % | 7.1 MiB | -0.1 % | 73.8 MiB | -0.9 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 493 ms | +2.1 % | 987 ms | -10.3 % | 467.9 MiB | -0.1 % | 187.6 MiB | +0.0 % | 0.24 |  |
| S3Scan | hardwoodProjectedScan | 175 ms | +0.1 % | 268 ms | -3.6 % | 105.8 MiB | +0.4 % | 150.1 MiB | +7.2 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 250 ms | +3.1 % | 718 ms | +0.2 % | 370.6 MiB | +17.2 % | 326.4 MiB | -10.7 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 315 ms | +1.3 % | 385 ms | +10.0 % | 39.9 MiB | +0.3 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 ms | -1.3 % | 72.5 ms | -1.1 % | 27.6 MiB | -0.0 % | 84.5 MiB | +1.9 % | 0.66 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 ms | -1.8 % | 87.6 ms | -1.5 % | 22.0 MiB | +0.0 % | 91.2 MiB | +0.9 % | **0.83** |  |
| WideScan | hardwoodColumnar | 362 ms | -3.5 % | 770 ms | -2.5 % | 233.4 MiB | +1.0 % | 377.1 MiB | -18.6 % | 0.73 |  |
| Write | hardwoodColumnar[ZSTD] | 102 ms | -0.5 % | 408 ms | -0.9 % | 81.5 MiB | -0.0 % | 140.2 MiB | -0.3 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 266 ms | -1.5 % | 588 ms | -2.1 % | 119.7 MiB | +0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** S3ScanBenchmark.hardwoodRemoteBesideWideRemote: cpu_ms -19.8 % from 5f5b27b66 to 5f3b19115
- **improvement** TimeWindowBenchmark.hardwoodRowFiltered[last25pct]: alloc_bytes -6.3 % from 25e397dd4 to 3d331abd6
