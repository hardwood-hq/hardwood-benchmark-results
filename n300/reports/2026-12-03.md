# Nightly 2026-12-03

| | |
|---|---|
| Version | 1.1.0-maina20a650-SNAPSHOT |
| Commit | [a20a650f0](https://github.com/hardwood-hq/hardwood/commit/a20a650f0cbcaf8a716f3809eeec7a1b10bae64b) |
| Run | 2026-12-03T03:01:30+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 47 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 215 ms | -1.6 % | 1,620 ms | -0.9 % | 369.7 MiB | -0.0 % | 155.8 MiB | -7.7 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,000 ms | -0.3 % | 2,470 ms | -1.6 % | 768.6 MiB | +0.1 % | 287.5 MiB | -1.1 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.407 ms | +1.4 % | 0.641 ms | +0.5 % | 39.2 KiB | -3.4 % | 71.8 MiB | +0.3 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.1 % | 52.4 ms | +0.1 % | 11.6 MiB | -0.4 % | 85.3 MiB | +1.2 % | 0.44 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.7 ms | +0.5 % | 142 ms | +0.6 % | 32.7 MiB | -0.5 % | 100.6 MiB | -2.6 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.7 ms | +0.7 % | 90.5 ms | +0.8 % | 40.7 MiB | +0.0 % | 85.9 MiB | +1.2 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 5.41 ms | +3.6 % | 20.6 ms | +1.5 % | 6.0 MiB | +0.0 % | 76.5 MiB | -0.1 % | 0.50 |  |
| Filter | hardwoodRowReader[matchAll] | 38.7 ms | -0.3 % | 102 ms | -1.6 % | 29.6 MiB | +0.0 % | 81.3 MiB | +7.5 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 5.98 ms | -1.1 % | 20 ms | -0.9 % | 5.4 MiB | -0.1 % | 75.4 MiB | +0.3 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | +0.3 % | 49.6 ms | -1.7 % | 31.8 MiB | -0.0 % | 73.6 MiB | -13.5 % | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | +0.2 % | 54.1 ms | -0.3 % | 31.9 MiB | -0.0 % | 90.6 MiB | +0.0 % | **0.95** |  |
| FlatScan | columnarDrain | 139 ms | -5.1 % | 895 ms | -0.4 % | 540.8 MiB | -0.2 % | 440.6 MiB | -9.5 % | 0.42 |  |
| FlatScan | hardwoodColumnar | 265 ms | -2.8 % | 1,035 ms | -3.9 % | 608.6 MiB | -0.1 % | 413.3 MiB | +5.2 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 427 ms | -2.6 % | 1,130 ms | -3.1 % | 294.3 MiB | -0.3 % | 1.7 GiB | -2.0 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.5 ms | -0.0 % | 146 ms | +0.4 % | 97.3 MiB | -0.1 % | 184.7 MiB | +0.4 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 ms | -1.0 % | 274 ms | -2.8 % | 99.3 MiB | -0.0 % | 214.4 MiB | +0.5 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 97.7 ms | -9.2 % | 610 ms | -6.0 % | 74.3 MiB | -0.4 % |  |  | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 ms | -2.7 % | 1,233 ms | -2.7 % | 170.3 MiB | -0.3 % | 253.8 MiB | +1.0 % | 0.79 |  |
| NarrowScan | hardwoodColumnar | 93 ms | +1.5 % | 539 ms | +0.5 % | 268.8 MiB | +0.1 % | 149.6 MiB | -5.2 % | 0.67 |  |
| NarrowScan | hardwoodRowReaderIndexed | 173 ms | +0.2 % | 577 ms | +1.5 % | 80.5 MiB | -0.2 % | 256.1 MiB | -8.7 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,645 ms | -4.5 % | 18,430 ms | -5.7 % | 6.0 GiB | +0.0 % | 230.4 MiB | +4.1 % | 0.31 |  |
| NestedScan | hardwoodRowReaderTyped | 162 ms | -0.4 % | 404 ms | -0.4 % | 180.9 MiB | +0.1 % | 606.1 MiB | -22.4 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 53.1 ms | -0.4 % | 363 ms | +0.1 % | 126.8 MiB | +0.0 % | 86.8 MiB | -1.0 % | 0.74 |  |
| NullableScan | hardwoodColumns[50] | 45.4 ms | -0.0 % | 277 ms | -0.4 % | 123.8 MiB | -0.0 % | 104.5 MiB | +6.3 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,314 ms | +0.1 % | 2,550 ms | +1.2 % | 1.1 GiB | -0.0 % | 142.0 MiB | -1.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 496 ms | -0.3 % | 3,592 ms | -0.4 % | 1.1 GiB | -0.0 % | 612.8 MiB | -17.3 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 308 ms | +0.2 % | 112 ms | -8.2 % | 21.6 MiB | +0.0 % | 73.8 MiB | +1.1 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | +1.7 % | 60 ms | +17.6 % | 7.2 MiB | +0.2 % | 73.1 MiB | -0.6 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 464 ms | -4.4 % | 1,103 ms | +4.4 % | 467.9 MiB | -0.1 % | 193.6 MiB | +1.6 % | 0.25 |  |
| S3Scan | hardwoodProjectedScan | 176 ms | +0.2 % | 272 ms | +1.2 % | 105.5 MiB | -0.1 % | 124.3 MiB | -7.3 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 240 ms | -2.5 % | 755 ms | +11.4 % | 370.6 MiB | +17.3 % | 351.4 MiB | +0.6 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 311 ms | +0.2 % | 285 ms | -18.0 % | 39.7 MiB | -0.3 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.6 ms | +0.2 % | 73.4 ms | -0.3 % | 27.6 MiB | +0.0 % | 82.0 MiB | -2.7 % | 0.66 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | -0.1 % | 87.6 ms | +0.3 % | 21.9 MiB | -0.3 % | 92.1 MiB | +3.2 % | **0.83** |  |
| WideScan | hardwoodColumnar | 349 ms | -0.9 % | 580 ms | -1.7 % | 230.2 MiB | -1.0 % | 501.1 MiB | +8.2 % | 0.77 |  |
| Write | hardwoodColumnar[ZSTD] | 102 ms | -0.4 % | 406 ms | -0.9 % | 81.5 MiB | -0.0 % | 138.2 MiB | -1.4 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 279 ms | +4.1 % | 605 ms | +1.3 % | 119.7 MiB | +0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **history** BloomFilterBenchmark.hardwoodBloom[absent]: alloc_bytes +47.9 % from 5f5b27b66 to 5f3b19115
- **improvement** FlatScanBenchmark.columnarDrain: cpu_ms -45.4 % from 5f5b27b66 to 5f3b19115
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: cpu_ms -6.8 %, wall_ms -9.9 % from 26bfc1275 to a20a650f0
