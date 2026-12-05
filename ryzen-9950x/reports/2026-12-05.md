# Nightly 2026-12-05

| | |
|---|---|
| Version | 1.1.0-main163e440-SNAPSHOT |
| Commit | [163e440df](https://github.com/hardwood-hq/hardwood/commit/163e440dfc20ee902ebb6a1f3520b559e1c3e798) |
| Run | 2026-12-05T03:00:52+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 47 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.5 ms | -0.1 % | 356 ms | +0.0 % | 388.5 MiB | +0.0 % | 172.7 MiB | -7.5 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | -0.6 % | 572 ms | -1.0 % | 785.6 MiB | -0.1 % | 283.9 MiB | -0.8 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0982 ms | +0.3 % | 0.165 ms | -0.6 % | 39.9 KiB | +1.3 % | 71.7 MiB | -0.1 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.35 ms | -0.6 % | 15.1 ms | +1.7 % | 14.3 MiB | -0.5 % | 86.9 MiB | -4.0 % | 0.57 |  |
| DictionaryFilter | hardwoodRowLtWide | 11.1 ms | +2.4 % | 38.7 ms | +3.4 % | 38.1 MiB | -0.1 % | 113.9 MiB | +1.0 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.88 ms | +0.2 % | 30.5 ms | -0.7 % | 42.0 MiB | +0.0 % | 92.1 MiB | -2.6 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | -12.7 % | 5.09 ms | -4.2 % | 6.8 MiB | -0.3 % | 76.6 MiB | -1.7 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.17 ms | -0.2 % | 30.7 ms | -0.0 % | 30.8 MiB | +0.0 % | 114.5 MiB | -0.4 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.32 ms | +3.1 % | 5.34 ms | +0.4 % | 6.1 MiB | +1.7 % | 76.3 MiB | +0.1 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.84 ms | -1.1 % | 14.7 ms | +0.3 % | 31.8 MiB | -0.0 % | 86.7 MiB | -2.7 % | **0.93** |  |
| FixedSizeListScan | rowFast[768] | 4.59 ms | +0.4 % | 14.9 ms | -0.5 % | 31.9 MiB | -0.1 % | 85.6 MiB | +1.3 % | **0.97** |  |
| FlatScan | columnarDrain | 31.2 ms | -0.3 % | 322 ms | -1.9 % | 558.1 MiB | +0.0 % | 548.9 MiB | +3.3 % | 0.45 |  |
| FlatScan | hardwoodColumnar | 58.9 ms | +0.7 % | 341 ms | +0.1 % | 624.3 MiB | +0.0 % | 424.9 MiB | -4.5 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 88.2 ms | +1.1 % | 363 ms | -0.5 % | 312.6 MiB | -0.0 % | 660.1 MiB | -24.1 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.06 ms | -1.6 % | 43.4 ms | -3.0 % | 98.1 MiB | -0.0 % | 247.3 MiB | +0.1 % | 0.74 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.46 ms | -0.3 % | 71.4 ms | -0.7 % | 93.7 MiB | -0.0 % | 248.2 MiB | -0.4 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.5 ms | -2.9 % | 159 ms | -4.2 % | 79.7 MiB | -0.3 % | 298.7 MiB | +3.8 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.8 ms | -2.0 % | 292 ms | -1.0 % | 200.1 MiB | -0.4 % | 347.7 MiB | +4.8 % | 0.72 |  |
| MixedRead | hardwoodColumnIdCity | 3.02 ms |  | 23.7 ms |  | 32.4 MiB |  | 96.7 MiB |  | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 6.28 ms |  | 29 ms |  | 44.2 MiB |  | 96.9 MiB |  | **0.93** |  |
| MixedRead | hardwoodColumnIdTags | 6.7 ms |  | 75.8 ms |  | 99.7 MiB |  | 140.9 MiB |  | 0.80 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.4 ms |  | 72.3 ms |  | 123.4 MiB |  | 143.5 MiB |  | **0.91** |  |
| MixedRead | hardwoodRowIdCity | 8.4 ms |  | 26.4 ms |  | 30.3 MiB |  | 116.4 MiB |  | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.02 ms |  | 29.2 ms |  | 30.5 MiB |  | 108.3 MiB |  | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 38 ms |  | 103 ms |  | 84.4 MiB |  | 151.1 MiB |  | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 ms |  | 90 ms |  | 84.7 MiB |  | 140.3 MiB |  | **0.96** |  |
| NarrowScan | hardwoodColumnar | 28 ms | -0.0 % | 203 ms | +0.2 % | 270.0 MiB | +0.0 % | 413.3 MiB | -3.3 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.7 % | 221 ms | +0.0 % | 83.0 MiB | +0.0 % | 239.3 MiB | +2.8 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 522 ms | -0.1 % | 5,678 ms | +2.7 % | 6.2 GiB | +2.7 % | 310.7 MiB | +1.3 % | 0.48 |  |
| NestedScan | hardwoodRowReaderTyped | 32 ms | -21.8 % | 97.8 ms | -20.5 % | 122.5 MiB | -30.1 % | 164.3 MiB | -53.5 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.2 % | 108 ms | -0.2 % | 130.6 MiB | -0.0 % | 108.5 MiB | -3.2 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +0.7 % | 86.6 ms | +0.3 % | 126.3 MiB | +0.0 % | 145.4 MiB | -2.2 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -2.0 % | 649 ms | -0.6 % | 1.1 GiB | -0.0 % | 152.9 MiB | -0.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.8 ms | +0.3 % | 1,188 ms | +0.3 % | 1.2 GiB | +0.0 % | 1.2 GiB | +41.5 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.4 % | 30 ms | +0.0 % | 21.6 MiB | +0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85.1 ms | +0.1 % | 23.3 ms | +1.8 % | 7.1 MiB | +0.3 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 183 ms | +1.6 % | 248 ms | +1.4 % | 475.9 MiB | +0.0 % | 194.7 MiB | -3.8 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.4 % | 63.3 ms | +0.9 % | 106.1 MiB | +0.0 % | 137.6 MiB | +0.6 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 ms | +1.7 % | 211 ms | +1.3 % | 340.4 MiB | +0.1 % | 364.0 MiB | -4.4 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | +0.0 % | 76 ms | +2.7 % | 39.5 MiB | -0.6 % | 81.9 MiB | -1.7 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 ms | -3.9 % | 21.7 ms | +0.1 % | 28.8 MiB | -0.1 % | 89.4 MiB | -1.6 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.69 ms | -0.8 % | 23.4 ms | +0.9 % | 24.1 MiB | -0.5 % | 97.9 MiB | +0.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 100 ms | -0.2 % | 205 ms | -0.6 % | 228.5 MiB | +0.4 % | 303.5 MiB | +4.5 % | 0.75 |  |
| Write | hardwoodColumnar[ZSTD] | 20.2 ms | -1.2 % | 94.2 ms | -0.4 % | 83.8 MiB | -0.0 % | 144.1 MiB | +1.4 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.1 ms | -1.0 % | 123 ms | -0.1 % | 122.1 MiB | -0.0 % | 167.6 MiB | +1.9 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** BinaryScanBenchmark.hardwoodColumnViews: cpu_ms -9.5 % from c37196860 to 0aa844047
- **improvement** BinaryScanBenchmark.hardwoodRowStrings: cpu_ms -8.9 % from c37196860 to 0aa844047
- **improvement** FilterBenchmark.hardwoodDefault[matchAll]: alloc_bytes -69.5 % from 29c1af9c1 to c37196860
- **improvement** FilterBenchmark.hardwoodDefault[selective]: alloc_bytes -62.3 % from 29c1af9c1 to c37196860
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: cpu_ms -5.7 %, wall_ms -6.6 % from 26bfc1275 to a20a650f0
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: wall_ms -21.8 % from c44bfa9db to 163e440df
