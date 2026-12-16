# Nightly 2026-12-16

| | |
|---|---|
| Version | 1.1.0-maind2473fa-SNAPSHOT |
| Commit | [d2473fae0](https://github.com/hardwood-hq/hardwood/commit/d2473fae09e5bd0fa4b63f044ccfc87f09a81c43) |
| Run | 2026-12-16T16:14:45+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 75 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 217 ms | +0.2 % | 1,614 ms | -0.6 % | 369.6 MiB | -0.0 % | 172.0 MiB | +6.4 % | 0.55 |  |
| BinaryScan | hardwoodRowStrings | 1,006 ms | -0.1 % | 2,480 ms | -0.2 % | 766.6 MiB | -0.1 % | 251.1 MiB | -13.5 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.397 ms | -0.8 % | 0.625 ms | -0.5 % | 39.2 KiB | -0.7 % | 71.5 MiB | +0.1 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.1 % | 52.7 ms | +0.4 % | 11.6 MiB | -0.2 % | 83.0 MiB | +3.0 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.2 ms | -3.9 % | 142 ms | -2.6 % | 33.0 MiB | +0.4 % | 98.1 MiB | -3.9 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | +0.1 % | 87.2 ms | -0.4 % | 40.7 MiB | -0.0 % | 93.6 MiB | +11.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.65 ms | -0.2 % | 21.3 ms | +6.0 % | 6.0 MiB | -0.1 % | 75.5 MiB | +0.8 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.3 ms | -0.3 % | 96.1 ms | -1.1 % | 29.6 MiB | -0.0 % | 86.4 MiB | +10.0 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.03 ms | -0.5 % | 20.1 ms | -1.2 % | 5.3 MiB | -0.0 % | 76.6 MiB | +3.7 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | +1.2 % | 50.8 ms | +1.0 % | 31.8 MiB | +0.0 % | 74.9 MiB | -0.2 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.7 ms | +0.6 % | 56.1 ms | +2.0 % | 31.9 MiB | +0.0 % | 91.1 MiB | +1.1 % | **0.94** |  |
| FlatScan | columnarDrain | 133 ms | -4.0 % | 871 ms | -2.0 % | 541.1 MiB | -0.0 % | 400.3 MiB | -10.0 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 252 ms | -5.6 % | 1,030 ms | -2.1 % | 608.8 MiB | +0.0 % | 379.8 MiB | -8.4 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 380 ms | -11.9 % | 1,100 ms | -4.1 % | 292.1 MiB | -0.9 % | 1.4 GiB | -6.7 % | **0.92** | bimodal |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.3 ms |  | 135 ms |  | 95.9 MiB |  | 182.5 MiB |  | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms |  | 277 ms |  | 99.2 MiB |  | 217.3 MiB |  | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 101 ms |  | 622 ms |  | 74.3 MiB |  | 228.6 MiB |  | 0.80 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 198 ms |  | 1,237 ms |  | 170.7 MiB |  | 255.6 MiB |  | 0.77 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | -0.0 % | 64.3 ms | +0.7 % | 32.4 MiB | -0.1 % | 83.9 MiB | -2.4 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 ms | +0.1 % | 84.6 ms | +0.0 % | 44.2 MiB | -0.0 % | 96.7 MiB | +0.8 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 25.7 ms | +1.2 % | 166 ms | +0.3 % | 100.9 MiB | -0.3 % | 107.8 MiB | -0.9 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 61.1 ms | +2.6 % | 177 ms | +1.0 % | 120.7 MiB | -0.2 % | 115.5 MiB | -1.8 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 39.8 ms | -0.0 % | 90.8 ms | +0.0 % | 29.6 MiB | -0.0 % | 102.9 MiB | +0.5 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | +0.0 % | 92.9 ms | -1.1 % | 29.4 MiB | +0.0 % | 100.6 MiB | +0.8 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 133 ms | -0.5 % | 234 ms | -1.1 % | 82.0 MiB | -1.7 % | 89.9 MiB | -17.0 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 ms | -0.0 % | 197 ms | -3.1 % | 82.6 MiB | -1.0 % | 114.2 MiB | -7.7 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 91.9 ms | -1.3 % | 535 ms | -0.2 % | 268.6 MiB | -0.1 % | 203.7 MiB | +16.0 % | 0.64 |  |
| NarrowScan | hardwoodRowReaderIndexed | 168 ms | -0.1 % | 570 ms | +0.0 % | 80.6 MiB | -0.1 % | 212.7 MiB | -5.1 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,700 ms | -0.5 % | 18,740 ms | -0.7 % | 6.2 GiB | +0.1 % | 241.0 MiB | +7.2 % | 0.30 |  |
| NestedScan | hardwoodRowReaderGeneric | 389 ms | -9.6 % | 897 ms | +0.2 % | 309.5 MiB | -4.0 % | 913.1 MiB | +32.2 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 413 ms | -6.5 % | 887 ms | -2.2 % | 256.4 MiB | -4.8 % | 713.1 MiB | -1.9 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 52.2 ms | -1.7 % | 360 ms | -0.4 % | 126.8 MiB | -0.0 % | 87.6 MiB | +2.0 % | 0.75 |  |
| NullableScan | hardwoodColumns[50] | 45 ms | -0.7 % | 273 ms | -1.1 % | 123.7 MiB | -0.1 % | 103.1 MiB | -1.3 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,310 ms | +0.0 % | 2,515 ms | -0.5 % | 1.1 GiB | -0.0 % | 144.3 MiB | +0.3 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 490 ms | -0.6 % | 3,564 ms | -0.4 % | 1.1 GiB | -0.0 % | 714.9 MiB | -17.4 % | 0.01 | not settled |
| S3Scan | hardwoodFixedSizeBloomLookup | 313 ms | +0.9 % | 150 ms | +13.2 % | 21.6 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 111 ms | +0.1 % | 54.4 ms | +2.7 % | 7.2 MiB | +0.3 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 478 ms | -2.5 % | 1,097 ms | -0.3 % | 468.6 MiB | +0.1 % | 194.1 MiB | +1.8 % | 0.25 |  |
| S3Scan | hardwoodProjectedScan | 177 ms | +0.9 % | 297 ms | +8.5 % | 105.8 MiB | +0.2 % | 132.3 MiB | +4.9 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 252 ms | +3.3 % | 750 ms | +12.3 % | 370.7 MiB | +17.3 % | 330.4 MiB | +6.9 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 308 ms | -0.3 % | 288 ms | -10.2 % | 39.6 MiB | +0.0 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.7 ms | +3.3 % | 74.3 ms | +1.7 % | 27.6 MiB | -0.0 % | 84.1 MiB | -0.1 % | 0.59 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | -0.5 % | 87 ms | +0.0 % | 22.0 MiB | +0.4 % | 75.3 MiB | -17.1 % | **0.82** |  |
| WideScan | hardwoodColumnar | 350 ms | -0.8 % | 590 ms | +1.1 % | 222.9 MiB | -0.5 % | 538.0 MiB | -0.4 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 273 ms |  | 1,325 ms |  | 131.5 MiB |  |  |  | 0.62 | not settled |
| Write | hardwoodColumnar[ZSTD] | 103 ms |  | 408 ms |  | 81.4 MiB |  | 143.7 MiB |  | 0.73 |  |
| Write | hardwoodRow[ZSTD] | 283 ms |  | 622 ms |  | 119.7 MiB |  |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodDefault[selective]: wall_ms -15.5 % from a20a650f0 to c44bfa9db
- **improvement** MixedReadBenchmark.hardwoodColumnIdTagsFiltered: alloc_bytes -62.6 % from c44bfa9db to 163e440df
- **improvement** WideScanBenchmark.hardwoodColumnar: alloc_bytes -99.8 % from a8cec26ae to 714f4834f
