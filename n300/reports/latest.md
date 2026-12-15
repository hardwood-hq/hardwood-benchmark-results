# Nightly 2026-12-15

| | |
|---|---|
| Version | 1.1.0-main714f483-SNAPSHOT |
| Commit | [714f4834f](https://github.com/hardwood-hq/hardwood/commit/714f4834f485664b29de455d1bf73d60d3c57ea5) |
| Run | 2026-12-15T03:02:14+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 57 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | +1.4 % | 1,636 ms | +2.1 % | 369.7 MiB | -0.1 % | 161.6 MiB | +2.4 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 1,008 ms | +0.1 % | 2,480 ms | -0.2 % | 767.3 MiB | -0.0 % | 290.4 MiB | +0.0 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.397 ms | -1.3 % | 0.625 ms | -2.7 % | 39.2 KiB | -0.7 % | 71.4 MiB | -0.3 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.2 ms | +1.1 % | 52.7 ms | +0.4 % | 11.6 MiB | +0.4 % | 80.6 MiB | -1.1 % | 0.42 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.3 ms | -1.2 % | 143 ms | -1.9 % | 32.8 MiB | -0.8 % | 89.9 MiB | -12.4 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -1.0 % | 87.2 ms | -3.4 % | 40.7 MiB | -0.0 % | 82.3 MiB | -3.2 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.62 ms | -1.1 % | 20.8 ms | +3.7 % | 6.0 MiB | -0.1 % | 74.9 MiB | -0.0 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.5 ms | +0.4 % | 97.1 ms | -0.7 % | 29.6 MiB | -0.1 % | 74.8 MiB | -7.4 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.03 ms | -0.5 % | 20.3 ms | +0.3 % | 5.3 MiB | -0.1 % | 74.6 MiB | +0.9 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | +0.6 % | 50.4 ms | +1.0 % | 31.8 MiB | -0.0 % | 75.0 MiB | +0.2 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | +0.3 % | 55.9 ms | +2.2 % | 31.9 MiB | -0.0 % | 91.1 MiB | +1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 137 ms | -1.5 % | 881 ms | -1.4 % | 541.7 MiB | +0.1 % | 482.3 MiB | +8.4 % | 0.43 |  |
| FlatScan | hardwoodColumnar | 266 ms | -0.2 % | 1,060 ms | +0.7 % | 608.7 MiB | +0.0 % | 429.9 MiB | +6.3 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 428 ms | -0.8 % | 1,137 ms | -0.9 % | 294.8 MiB | +0.0 % | 917.4 MiB | -42.1 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.2 ms | -6.1 % | 134 ms | -7.6 % | 95.9 MiB | -1.4 % | 188.0 MiB | +1.2 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.7 ms | -0.4 % | 278 ms | -0.6 % | 99.2 MiB | -0.1 % | 216.6 MiB | -0.1 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99 ms | +0.6 % | 606 ms | -0.4 % | 74.4 MiB | +0.1 % | 214.7 MiB | -2.6 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 194 ms | -1.1 % | 1,222 ms | -0.9 % | 170.4 MiB | -0.0 % | 249.5 MiB | -1.6 % | 0.79 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | -0.0 % | 64.2 ms | +0.6 % | 32.4 MiB | -0.1 % | 88.7 MiB | +3.3 % | **0.81** | not settled |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 ms | -0.4 % | 84.6 ms | -0.4 % | 44.2 MiB | -0.0 % | 95.7 MiB | -0.2 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 25.1 ms | -2.9 % | 162 ms | -3.5 % | 100.9 MiB | -0.4 % | 108.7 MiB | -2.0 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.6 ms | -0.6 % | 174 ms | -1.8 % | 121.0 MiB | -0.3 % | 117.6 MiB | +0.7 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.8 ms | -0.0 % | 90 ms | -0.9 % | 29.6 MiB | +0.1 % | 102.4 MiB | -0.2 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | +0.2 % | 93.2 ms | -1.3 % | 29.4 MiB | +0.1 % | 100.0 MiB | +1.2 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | +0.0 % | 236 ms | -0.8 % | 83.2 MiB | -0.5 % | 125.5 MiB | +16.5 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 ms | -0.2 % | 205 ms | +1.6 % | 83.1 MiB | -0.4 % | 133.2 MiB | +11.9 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 92.6 ms | -1.1 % | 530 ms | -1.2 % | 268.4 MiB | -0.1 % | 149.2 MiB | -15.0 % | 0.67 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | -0.0 % | 563 ms | -1.2 % | 80.8 MiB | +0.4 % | 301.6 MiB | +34.6 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,695 ms | -0.7 % | 18,790 ms | -1.0 % | 6.2 GiB | +0.1 % | 234.6 MiB | +5.0 % | 0.31 |  |
| NestedScan | hardwoodRowReaderGeneric | 426 ms | -1.6 % | 887 ms | -1.8 % | 309.4 MiB | -7.8 % | 688.1 MiB | -0.7 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 436 ms | -2.7 % | 907 ms | +0.0 % | 256.5 MiB | -9.1 % | 737.1 MiB | +2.9 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 52.2 ms | -1.7 % | 360 ms | -0.7 % | 126.8 MiB | -0.1 % | 85.4 MiB | -1.6 % | 0.75 |  |
| NullableScan | hardwoodColumns[50] | 45.1 ms | -0.6 % | 274 ms | -1.0 % | 123.7 MiB | -0.1 % | 108.9 MiB | +8.1 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,308 ms | -0.1 % | 2,498 ms | -1.2 % | 1.1 GiB | -0.0 % | 142.6 MiB | -0.9 % | **0.98** | not settled |
| OneBrc | hardwoodColumnSplits | 491 ms | -0.5 % | 3,562 ms | -0.8 % | 1.1 GiB | -0.0 % | 908.7 MiB | +32.1 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 314 ms | +2.4 % | 118 ms | -11.3 % | 21.6 MiB | +0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 110 ms | -1.9 % | 56.7 ms | +6.9 % | 7.2 MiB | -0.0 % | 73.8 MiB | +0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 502 ms | +2.4 % | 1,065 ms | -3.2 % | 469.5 MiB | +0.3 % | 194.8 MiB | +2.2 % | 0.23 | bimodal |
| S3Scan | hardwoodProjectedScan | 176 ms | +0.9 % | 272 ms | -0.6 % | 105.4 MiB | -0.1 % | 126.1 MiB | +0.2 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 245 ms | +0.6 % | 658 ms | -4.9 % | 316.0 MiB | -0.0 % | 309.1 MiB | -5.7 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 309 ms | +0.1 % | 332 ms | +3.9 % | 39.8 MiB | +0.5 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | +0.6 % | 72.1 ms | -1.2 % | 27.6 MiB | -0.0 % | 84.1 MiB | -0.1 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.7 ms | +0.1 % | 87 ms | -0.6 % | 21.9 MiB | -0.1 % | 94.1 MiB | +3.7 % | **0.82** |  |
| WideScan | hardwoodColumnar | 351 ms | -0.5 % | 590 ms | +1.7 % | 223.7 MiB | -2.1 % | 540.4 MiB | +1.2 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 272 ms |  | 1,328 ms |  | 131.3 MiB |  | 372.0 MiB |  | 0.61 | not settled |
| Write | hardwoodColumnar[ZSTD] | 102 ms | +0.3 % | 413 ms | +0.7 % | 81.6 MiB | +0.1 % | 139.8 MiB | -0.0 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 279 ms | -0.1 % | 612 ms | +0.8 % | 119.7 MiB | +0.0 % |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: alloc_bytes -53.2 % from cb41af6d0 to fe06a5d09
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: alloc_bytes -23.9 % from 5f3b19115 to 5c428366f
- **improvement** S3ScanBenchmark.hardwoodFixedSizeBloomLookup: cpu_ms -53.8 % from cb41af6d0 to fe06a5d09
