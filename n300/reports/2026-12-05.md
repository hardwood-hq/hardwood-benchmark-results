# Nightly 2026-12-05

| | |
|---|---|
| Version | 1.1.0-main163e440-SNAPSHOT |
| Commit | [163e440df](https://github.com/hardwood-hq/hardwood/commit/163e440dfc20ee902ebb6a1f3520b559e1c3e798) |
| Run | 2026-12-05T03:01:29+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 72 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 214 ms | -1.1 % | 1,596 ms | -1.2 % | 369.9 MiB | +0.0 % | 152.6 MiB | -9.6 % | 0.55 |  |
| BinaryScan | hardwoodRowStrings | 1,007 ms | +0.3 % | 2,485 ms | +0.6 % | 769.2 MiB | +0.1 % | 251.4 MiB | -13.4 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.407 ms | +0.9 % | 0.643 ms | +0.3 % | 39.7 KiB | +1.2 % | 71.6 MiB | -0.3 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.1 % | 52.4 ms | -0.2 % | 11.5 MiB | -0.8 % | 76.7 MiB | -7.2 % | 0.42 |  |
| DictionaryFilter | hardwoodRowLtWide | 44.7 ms | +5.0 % | 147 ms | +4.0 % | 33.2 MiB | +1.0 % | 93.1 MiB | -9.3 % | 0.28 |  |
| Filter | hardwoodDefault[matchAll] | 17.6 ms | -0.1 % | 90.3 ms | +0.4 % | 40.7 MiB | +0.0 % | 84.0 MiB | -1.2 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.76 ms | -8.5 % | 20.1 ms | -2.1 % | 6.0 MiB | -0.4 % | 73.1 MiB | -3.5 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.4 ms | -6.0 % | 99.6 ms | -3.7 % | 29.6 MiB | +0.0 % | 107.3 MiB | +41.2 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.06 ms | +0.3 % | 20.2 ms | -0.3 % | 5.4 MiB | +0.0 % | 73.9 MiB | -1.7 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.3 ms | -0.2 % | 49.8 ms | -0.6 % | 31.8 MiB | -0.0 % | 90.4 MiB | +20.7 % | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.1 % | 54.4 ms | +0.4 % | 31.9 MiB | -0.1 % | 91.1 MiB | +0.3 % | **0.95** |  |
| FlatScan | columnarDrain | 139 ms | -0.3 % | 889 ms | -0.6 % | 541.0 MiB | +0.0 % | 498.0 MiB | +2.3 % | 0.42 |  |
| FlatScan | hardwoodColumnar | 266 ms | -0.4 % | 1,035 ms | -3.0 % | 608.5 MiB | -0.0 % | 414.8 MiB | +2.5 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 423 ms | -2.6 % | 1,130 ms | +0.0 % | 293.6 MiB | -0.2 % | 631.0 MiB | -63.3 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.7 ms | +0.6 % | 145 ms | -1.1 % | 97.3 MiB | -0.0 % | 187.5 MiB | +1.9 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54 ms | +0.7 % | 279 ms | +1.1 % | 99.3 MiB | -0.0 % | 227.7 MiB | +5.1 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.5 ms | -8.3 % | 607 ms | -6.0 % | 74.3 MiB | -0.3 % | 220.4 MiB | +1.7 % | 0.78 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 195 ms | -1.9 % | 1,235 ms | -2.0 % | 170.7 MiB | +0.0 % | 254.1 MiB | +1.2 % | 0.80 |  |
| MixedRead | hardwoodColumnIdCity | 12.9 ms |  | 65.3 ms |  | 32.4 MiB |  | 85.9 MiB |  | 0.80 |  |
| MixedRead | hardwoodColumnIdCityFiltered | 25.7 ms |  | 98.8 ms |  | 44.2 MiB |  | 90.9 MiB |  | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 32.5 ms |  | 223 ms |  | 102.2 MiB |  | 129.4 MiB |  | 0.56 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 63.5 ms |  | 240 ms |  | 122.7 MiB |  | 125.4 MiB |  | **0.91** |  |
| MixedRead | hardwoodRowIdCity | 39.2 ms |  | 91.2 ms |  | 29.5 MiB |  | 111.9 MiB |  | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.2 ms |  | 99.6 ms |  | 29.3 MiB |  | 101.9 MiB |  | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 135 ms |  | 286 ms |  | 85.1 MiB |  | 115.8 MiB |  | **0.96** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 99.2 ms |  | 256 ms |  | 85.5 MiB |  | 123.8 MiB |  | **0.94** |  |
| NarrowScan | hardwoodColumnar | 92.8 ms | -0.2 % | 536 ms | -0.3 % | 268.6 MiB | -0.0 % | 162.3 MiB | +5.7 % | 0.67 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | -2.0 % | 570 ms | +0.3 % | 80.6 MiB | +0.1 % | 259.0 MiB | -1.8 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,714 ms | +0.3 % | 19,090 ms | +0.6 % | 6.2 GiB | +2.6 % | 224.8 MiB | +0.9 % | 0.31 |  |
| NestedScan | hardwoodRowReaderTyped | 140 ms | -13.9 % | 364 ms | -10.0 % | 123.9 MiB | -31.4 % | 221.1 MiB | -71.7 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 53.2 ms | -0.1 % | 363 ms | -0.1 % | 126.9 MiB | +0.0 % | 85.9 MiB | -1.5 % | 0.74 |  |
| NullableScan | hardwoodColumns[50] | 45.2 ms | -0.4 % | 275 ms | -1.0 % | 123.8 MiB | -0.0 % | 100.7 MiB | +1.2 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,304 ms | -0.8 % | 2,525 ms | -0.2 % | 1.1 GiB | -0.0 % | 143.6 MiB | -2.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | -0.3 % | 3,589 ms | -0.2 % | 1.1 GiB | -0.0 % | 681.3 MiB | -0.9 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 310 ms | +0.8 % | 115 ms | +2.2 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 111 ms | +0.1 % | 57 ms | +11.8 % | 7.2 MiB | -0.1 % | 73.6 MiB | -0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 490 ms | +1.1 % | 1,143 ms | +3.9 % | 468.4 MiB | +0.1 % | 196.6 MiB | -1.3 % | 0.24 |  |
| S3Scan | hardwoodProjectedScan | 177 ms | +0.5 % | 280 ms | +5.0 % | 105.6 MiB | +0.0 % | 137.6 MiB | +5.0 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 239 ms | -2.6 % | 698 ms | +2.9 % | 316.0 MiB | -0.0 % | 333.4 MiB | -4.6 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 309 ms | -0.5 % | 308 ms | -11.5 % | 39.6 MiB | -0.6 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.1 ms | -3.5 % | 73.1 ms | -0.8 % | 27.6 MiB | -0.1 % | 81.9 MiB | -0.5 % | 0.62 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.8 ms | +0.8 % | 87.8 ms | +0.6 % | 21.9 MiB | -0.1 % | 75.3 MiB | -18.3 % | **0.82** |  |
| WideScan | hardwoodColumnar | 342 ms | -2.1 % | 573 ms | -1.1 % | 228.4 MiB | -0.4 % | 495.2 MiB | -1.2 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 102 ms | -0.2 % | 415 ms | +1.1 % | 81.6 MiB | +0.1 % | 137.7 MiB | -0.5 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 279 ms | +0.2 % | 602 ms | +0.4 % | 119.7 MiB | -0.0 % |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: wall_ms -13.6 % from c44bfa9db to 163e440df
