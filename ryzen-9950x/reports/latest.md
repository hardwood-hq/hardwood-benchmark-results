# Nightly 2026-12-14

| | |
|---|---|
| Version | 1.1.0-maina8cec26-SNAPSHOT |
| Commit | [a8cec26ae](https://github.com/hardwood-hq/hardwood/commit/a8cec26aee42a579c616d3b401c76bce9742b1c4) |
| Run | 2026-12-14T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 64 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.5 ms | -0.1 % | 357 ms | +0.2 % | 388.7 MiB | +0.1 % | 183.9 MiB | -3.5 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | -0.2 % | 572 ms | +0.0 % | 785.5 MiB | -0.1 % | 292.9 MiB | +3.0 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0985 ms | +0.2 % | 0.165 ms | -0.0 % | 39.9 KiB | +1.1 % | 71.7 MiB | -0.2 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.34 ms | -0.8 % | 15.1 ms | +0.2 % | 14.4 MiB | +0.1 % | 89.1 MiB | -1.1 % | 0.57 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.7 ms | -2.5 % | 38.2 ms | +0.6 % | 38.1 MiB | +0.0 % | 115.4 MiB | +1.3 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.2 % | 30.6 ms | +0.2 % | 42.0 MiB | +0.1 % | 96.6 MiB | +2.2 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | -0.3 % | 5.09 ms | +0.0 % | 6.8 MiB | +0.1 % | 78.4 MiB | +1.3 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.1 % | 30.8 ms | +0.3 % | 30.8 MiB | +0.1 % | 116.4 MiB | -3.2 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.31 ms | -0.3 % | 5.35 ms | +0.1 % | 6.1 MiB | +0.1 % | 76.1 MiB | -0.1 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | -0.1 % | 14.7 ms | -0.0 % | 31.9 MiB | +0.0 % | 86.0 MiB | -3.9 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.61 ms | +0.3 % | 14.9 ms | -0.5 % | 31.9 MiB | +0.0 % | 88.4 MiB | +1.4 % | **0.96** |  |
| FlatScan | columnarDrain | 31.6 ms | +1.1 % | 324 ms | -0.5 % | 562.8 MiB | +0.8 % | 518.2 MiB | -3.5 % | 0.48 |  |
| FlatScan | hardwoodColumnar | 59.4 ms | +1.1 % | 336 ms | -1.4 % | 629.4 MiB | +0.8 % | 771.6 MiB | +75.9 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 88.6 ms | +0.6 % | 368 ms | +0.9 % | 317.5 MiB | +1.6 % | 543.3 MiB | -17.7 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.14 ms | +1.2 % | 43.1 ms | -1.2 % | 100.1 MiB | +2.0 % | 240.7 MiB | -2.3 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | +0.3 % | 72.1 ms | +0.4 % | 93.7 MiB | +0.0 % | 246.8 MiB | -0.6 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.8 ms | +2.4 % | 160 ms | -0.9 % | 79.5 MiB | -0.2 % | 304.5 MiB | +3.4 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.2 ms | +1.0 % | 285 ms | -2.5 % | 199.2 MiB | -0.4 % | 326.6 MiB | -1.8 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.02 ms | -0.0 % | 23.6 ms | +0.5 % | 32.4 MiB | +0.1 % | 99.2 MiB | +0.4 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 ms | -1.0 % | 27.9 ms | -0.2 % | 44.3 MiB | +0.1 % | 103.2 MiB | +1.8 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.13 ms | -1.0 % | 61.9 ms | -0.3 % | 97.9 MiB | -0.1 % | 125.3 MiB | +6.5 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.8 ms | -2.0 % | 56.4 ms | -12.4 % | 120.4 MiB | -1.2 % | 130.9 MiB | -1.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.61 ms | +0.7 % | 26.6 ms | +0.9 % | 30.4 MiB | +0.2 % | 105.6 MiB | -1.8 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.2 ms | +0.0 % | 29.4 ms | +0.3 % | 30.5 MiB | -0.0 % | 110.4 MiB | +3.1 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.6 ms | +0.0 % | 80.7 ms | +0.0 % | 82.5 MiB | -0.4 % | 149.4 MiB | +33.5 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 ms | -0.5 % | 71.1 ms | +0.4 % | 83.0 MiB | -0.0 % | 132.7 MiB | -3.0 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28 ms | -0.1 % | 203 ms | -0.1 % | 270.2 MiB | +0.1 % | 396.1 MiB | -4.2 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.2 % | 222 ms | +0.2 % | 83.1 MiB | +0.1 % | 236.0 MiB | +0.7 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 553 ms | +6.0 % | 5,698 ms | +1.3 % | 6.6 GiB | +6.2 % | 306.6 MiB | -1.3 % | 0.50 |  |
| NestedScan | hardwoodRowReaderGeneric | 111 ms |  | 263 ms |  | 335.0 MiB |  | 364.4 MiB |  | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 112 ms |  | 264 ms |  | 281.5 MiB |  | 421.1 MiB |  | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.3 % | 108 ms | -0.3 % | 130.8 MiB | +0.2 % | 107.3 MiB | -3.7 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +0.0 % | 85.9 ms | -0.4 % | 126.6 MiB | +0.2 % | 148.8 MiB | +0.9 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | +0.0 % | 649 ms | -0.2 % | 1.1 GiB | +0.1 % | 154.6 MiB | +0.6 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.8 ms | -0.0 % | 1,185 ms | +0.0 % | 1.2 GiB | +0.1 % | 1.4 GiB | +19.7 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 269 ms | -0.5 % | 32.5 ms | +8.3 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85.1 ms | +0.1 % | 24.2 ms | +7.4 % | 7.1 MiB | -0.3 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 180 ms | -0.8 % | 247 ms | -0.7 % | 476.6 MiB | +0.1 % | 196.8 MiB | +0.3 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.1 % | 65.6 ms | +1.7 % | 106.1 MiB | +0.2 % | 131.9 MiB | -3.8 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 ms | +0.1 % | 207 ms | -2.1 % | 342.2 MiB | +0.6 % | 395.8 MiB | +0.9 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | +0.0 % | 80 ms | +5.3 % | 39.7 MiB | +0.7 % | 81.0 MiB | -2.2 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 ms | -0.1 % | 21.8 ms | +0.1 % | 28.8 MiB | +0.1 % | 96.1 MiB | +4.8 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.68 ms | -0.2 % | 23.2 ms | -0.1 % | 24.2 MiB | -0.1 % | 100.2 MiB | +0.8 % | **0.84** |  |
| WideScan | hardwoodColumnar | 16,804 ms | +16593.6 % | 19,200 ms | +9175.4 % | 126.6 GiB | +56813.6 % | 1019.2 MiB | +235.8 % | **0.98** |  |
| Write | hardwoodColumnar[ZSTD] | 20.3 ms | -0.6 % | 94.3 ms | -0.1 % | 83.8 MiB | +0.0 % | 142.3 MiB | +0.7 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 55.8 ms | +0.3 % | 123 ms | +0.1 % | 122.2 MiB | +0.0 % | 165.1 MiB | -1.5 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** WideScanBenchmark.hardwoodColumnar: alloc_bytes +35575.9 %, cpu_ms +9115.2 %, wall_ms +16426.0 % from 8b72a5e4c to a8cec26ae; side by side alloc_bytes +57749.8 %, cpu_ms +8969.5 %, wall_ms +16381.9 %
- **improvement** DictionaryFilterBenchmark.hardwoodRowIn: wall_ms -96.9 % from 29c1af9c1 to c37196860
- **improvement** MixedReadBenchmark.hardwoodRowIdCityFiltered: cpu_ms -47.2 % from c37196860 to c44bfa9db
- **improvement** MixedReadBenchmark.hardwoodRowIdTags: alloc_bytes -61.1 % from c44bfa9db to 163e440df
- **improvement** MixedReadBenchmark.hardwoodRowIdTagsFiltered: alloc_bytes -60.9 %, cpu_ms -43.8 % from c44bfa9db to 163e440df
- **improvement** MixedReadBenchmark.hardwoodRowIdTagsFiltered: alloc_bytes -39.8 % from cb41af6d0 to fe06a5d09
- **improvement** WriteBenchmark.hardwoodRow[ZSTD]: wall_ms -38.7 % from c37196860 to 0aa844047
