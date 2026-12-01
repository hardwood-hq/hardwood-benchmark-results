# Nightly 2026-12-01

| | |
|---|---|
| Version | 1.1.0-maineda83ff-SNAPSHOT |
| Commit | [eda83ff35](https://github.com/hardwood-hq/hardwood/commit/eda83ff35bac3ae1484435bb82932020ff73b8e3) |
| Run | 2026-12-01T03:01:27+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 54 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 217 ms | -2.9 % | 1,610 ms | -3.4 % | 369.3 MiB | -0.1 % | 170.3 MiB | +0.9 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,005 ms | +0.5 % | 2,495 ms | -1.4 % | 768.2 MiB | +0.1 % | 290.4 MiB | -1.1 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.403 ms | +0.4 % | 0.637 ms | -0.2 % | 39.2 KiB | -3.5 % | 71.5 MiB | -0.1 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.3 % | 52.5 ms | +0.2 % | 11.6 MiB | -0.8 % | 82.7 MiB | -2.0 % | 0.44 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.3 ms | -3.3 % | 141 ms | -3.7 % | 33.0 MiB | +1.4 % | 88.9 MiB | -19.3 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -1.0 % | 87.8 ms | -2.7 % | 40.7 MiB | +0.0 % | 84.9 MiB | -0.8 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 5.2 ms | -2.4 % | 19.7 ms | -3.6 % | 6.0 MiB | +0.0 % | 75.8 MiB | -1.5 % | 0.48 |  |
| Filter | hardwoodRowReader[matchAll] | 38.8 ms | -0.1 % | 104 ms | -0.4 % | 29.6 MiB | -0.0 % | 76.0 MiB | -0.6 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 6.15 ms | +1.6 % | 21.2 ms | +6.0 % | 5.3 MiB | -0.4 % | 74.9 MiB | -0.4 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms |  | 50.2 ms |  | 31.8 MiB |  | 95.1 MiB |  | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms |  | 54.7 ms |  | 31.9 MiB |  | 91.1 MiB |  | **0.95** |  |
| FlatScan | columnarDrain | 138 ms | -7.6 % | 886 ms | -4.1 % | 541.0 MiB | -0.2 % | 439.3 MiB | -4.2 % | 0.42 |  |
| FlatScan | hardwoodColumnar | 267 ms | -2.4 % | 1,040 ms | -4.1 % | 608.6 MiB | -0.1 % | 372.6 MiB | -5.2 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 435 ms | +0.2 % | 1,120 ms | -4.0 % | 294.4 MiB | -0.3 % | 811.4 MiB | -54.4 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.2 ms | -0.8 % | 147 ms | +1.5 % | 97.3 MiB | -0.1 % | 183.4 MiB | -2.0 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 ms | -23.3 % | 276 ms | -28.6 % | 99.3 MiB | -0.0 % | 213.3 MiB | +1.8 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 107 ms | -1.5 % | 655 ms | -0.9 % | 74.5 MiB | +0.1 % | 220.8 MiB | -0.2 % | 0.76 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 200 ms | -1.2 % | 1,260 ms | -0.6 % | 170.9 MiB | +0.1 % | 250.8 MiB | -0.5 % | 0.79 |  |
| NarrowScan | hardwoodColumnar | 91.6 ms | -2.1 % | 533 ms | -1.0 % | 268.6 MiB | +0.1 % | 153.2 MiB | -8.1 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 172 ms | +1.5 % | 572 ms | +0.0 % | 80.6 MiB | +0.0 % | 282.7 MiB | +1.2 % | **0.88** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,717 ms | -4.0 % | 19,050 ms | -5.1 % | 6.0 GiB | -0.1 % | 215.8 MiB | -3.4 % | 0.31 |  |
| NestedScan | hardwoodRowReaderTyped | 163 ms | -0.3 % | 400 ms | -1.4 % | 180.7 MiB | -0.1 % | 784.9 MiB | +4.1 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 53.4 ms | -38.8 % | 363 ms | -43.9 % | 126.8 MiB | -0.1 % | 90.4 MiB | +2.4 % | 0.73 |  |
| NullableScan | hardwoodColumns[50] | 45.3 ms | -50.0 % | 278 ms | -58.8 % | 123.8 MiB | +0.0 % | 98.3 MiB | +14.5 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,314 ms | +0.1 % | 2,522 ms | +0.1 % | 1.1 GiB | -0.0 % | 146.8 MiB | +2.0 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 491 ms | -1.4 % | 3,572 ms | -1.3 % | 1.1 GiB | -0.0 % | 814.1 MiB | +21.8 % | 0.01 | not settled |
| S3Scan | hardwoodFixedSizeBloomLookup | 308 ms | +0.3 % | 108 ms | -15.7 % | 21.6 MiB | -0.3 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 110 ms | -1.3 % | 48.9 ms | -11.1 % | 7.1 MiB | -0.1 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 485 ms | -1.7 % | 1,033 ms | -7.2 % | 467.5 MiB | -0.2 % | 190.6 MiB | +1.6 % | 0.24 |  |
| S3Scan | hardwoodProjectedScan | 176 ms | +0.3 % | 247 ms | -8.1 % | 105.5 MiB | -0.1 % | 134.1 MiB | -4.2 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 257 ms | +4.6 % | 738 ms | +3.0 % | 370.8 MiB | +17.3 % | 441.2 MiB | +21.8 % | 0.10 |  |
| S3Scan | hardwoodWideFilteredScan | 310 ms | -0.6 % | 355 ms | -2.1 % | 39.8 MiB | -0.0 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.7 ms | +0.7 % | 74.1 ms | +0.7 % | 27.6 MiB | +0.0 % | 84.3 MiB | +1.6 % | 0.65 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 ms | -1.2 % | 87.3 ms | -1.5 % | 21.9 MiB | -0.4 % | 93.1 MiB | +5.7 % | **0.83** |  |
| WideScan | hardwoodColumnar | 350 ms | -3.5 % | 573 ms | -25.5 % | 229.2 MiB | -1.6 % | 511.1 MiB | +19.9 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 102 ms | -0.7 % | 410 ms | +0.0 % | 81.5 MiB | -0.0 % | 138.5 MiB | -1.2 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 279 ms | +4.1 % | 598 ms | +1.3 % | 119.7 MiB | -0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **history** BloomFilterBenchmark.hardwoodBloom[absent]: cpu_ms +37.4 % from 4e51455c6 to 5f5b27b66
- **improvement** FloatEncodingBenchmark.hardwoodRead[ZSTD][BYTE_STREAM_SPLIT]: cpu_ms -27.9 %, wall_ms -23.1 % from 481625169 to 58e1b53ad
- **improvement** NullableScanBenchmark.hardwoodColumns[10]: cpu_ms -43.8 %, wall_ms -39.2 % from 58e1b53ad to eda83ff35
- **improvement** NullableScanBenchmark.hardwoodColumns[50]: cpu_ms -59.9 %, wall_ms -50.1 % from 58e1b53ad to eda83ff35
