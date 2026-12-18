# Nightly 2026-12-18

| | |
|---|---|
| Version | 1.1.0-mainbbed492-SNAPSHOT |
| Commit | [bbed492ec](https://github.com/hardwood-hq/hardwood/commit/bbed492ec4b8f127ee4d53ee380dbfb54d9e24fd) |
| Run | 2026-12-18T03:00:18+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 48 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.7 ms | +0.2 % | 352 ms | -1.6 % | 388.6 MiB | +0.1 % | 202.7 MiB | +5.1 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | +0.4 % | 568 ms | -0.4 % | 786.3 MiB | +0.1 % | 249.3 MiB | -14.3 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0968 ms | -1.1 % | 0.164 ms | -0.4 % | 39.4 KiB | -0.2 % | 71.6 MiB | -0.0 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.21 ms | +0.3 % | 14.8 ms | +1.5 % | 13.8 MiB | +0.6 % | 89.2 MiB | -2.0 % | 0.52 | not settled |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +1.2 % | 38 ms | +0.4 % | 38.0 MiB | -0.1 % | 113.8 MiB | -1.4 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.88 ms | +0.4 % | 30.7 ms | +0.5 % | 41.9 MiB | -0.0 % | 96.1 MiB | -0.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | +0.4 % | 5.1 ms | +0.2 % | 6.8 MiB | -0.2 % | 77.6 MiB | -0.2 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.18 ms | +0.2 % | 31 ms | +1.1 % | 30.8 MiB | -0.0 % | 140.1 MiB | +16.6 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | -3.7 % | 5.3 ms | -1.0 % | 6.0 MiB | -1.7 % | 76.1 MiB | +0.1 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | +0.4 % | 14.6 ms | -0.8 % | 31.8 MiB | +0.0 % | 87.2 MiB | -1.3 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.61 ms | +0.4 % | 14.9 ms | -0.3 % | 31.9 MiB | +0.0 % | 87.2 MiB | -1.7 % | **0.96** |  |
| FlatScan | columnarDrain | 30.1 ms | -1.0 % | 324 ms | +0.0 % | 557.7 MiB | -0.0 % | 547.6 MiB | +2.0 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 53.9 ms | -0.6 % | 338 ms | +0.5 % | 625.2 MiB | +0.2 % | 477.3 MiB | +8.1 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.5 ms | -1.1 % | 365 ms | +1.2 % | 313.2 MiB | +0.3 % | 626.1 MiB | +4.2 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 ms | -0.5 % | 41.9 ms | -1.1 % | 96.7 MiB | -0.0 % | 240.8 MiB | -0.9 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 ms | +0.2 % | 72.1 ms | +0.1 % | 93.6 MiB | -0.0 % | 243.5 MiB | -3.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.7 ms | +0.8 % | 157 ms | -2.2 % | 79.7 MiB | +0.0 % | 292.3 MiB | -0.2 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.5 ms | -0.7 % | 299 ms | +1.2 % | 200.5 MiB | +0.2 % | 330.3 MiB | +0.2 % | 0.74 |  |
| MixedRead | hardwoodColumnIdCity | 3.03 ms | +0.1 % | 23.6 ms | +1.0 % | 32.4 MiB | -0.0 % | 96.0 MiB | -4.0 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.49 ms | +0.1 % | 27.6 ms | -0.8 % | 44.2 MiB | -0.0 % | 101.3 MiB | -1.7 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.1 ms | -0.5 % | 60.8 ms | -1.8 % | 97.7 MiB | -0.2 % | 137.2 MiB | +9.5 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 ms | +2.2 % | 55.9 ms | -0.8 % | 120.3 MiB | -0.0 % | 124.7 MiB | -2.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.53 ms | -0.5 % | 26.1 ms | -1.0 % | 30.3 MiB | +0.0 % | 119.6 MiB | +12.0 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 ms | -0.1 % | 29.1 ms | -0.6 % | 30.5 MiB | -0.0 % | 106.2 MiB | +0.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.6 ms | +0.3 % | 80.7 ms | +0.0 % | 82.7 MiB | +0.0 % | 113.1 MiB | -9.2 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | +0.0 % | 70.3 ms | -0.4 % | 83.0 MiB | +0.1 % | 108.3 MiB | -15.1 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.1 % | 202 ms | -0.3 % | 270.3 MiB | +0.1 % | 396.1 MiB | -4.1 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.0 % | 222 ms | +0.2 % | 82.8 MiB | -0.1 % | 232.9 MiB | +0.1 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 501 ms | -3.9 % | 5,726 ms | +2.3 % | 6.3 GiB | +0.3 % | 383.7 MiB | +25.1 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 101 ms | -1.1 % | 255 ms | +0.0 % | 315.3 MiB | -0.1 % | 423.8 MiB | +5.0 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 106 ms | -0.4 % | 254 ms | -0.4 % | 262.1 MiB | -0.2 % | 348.3 MiB | -4.7 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.2 % | 107 ms | -0.9 % | 130.5 MiB | -0.0 % | 111.0 MiB | +3.5 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | -0.0 % | 85.5 ms | -0.4 % | 126.3 MiB | +0.0 % | 145.9 MiB | -0.9 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 274 ms | +0.1 % | 649 ms | +0.2 % | 1.1 GiB | +0.0 % | 151.7 MiB | -2.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.0 % | 1,187 ms | +0.2 % | 1.2 GiB | -0.0 % | 710.6 MiB | +8.7 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | +0.1 % | 30 ms | +0.0 % | 21.6 MiB | -0.2 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85.1 ms | +0.1 % | 23.3 ms | +0.0 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 182 ms | +1.0 % | 252 ms | +2.7 % | 476.0 MiB | +0.0 % | 206.4 MiB | +4.9 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | -0.4 % | 61.1 ms | -5.2 % | 105.9 MiB | -0.0 % | 142.1 MiB | +7.7 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | +0.1 % | 219 ms | +3.1 % | 340.1 MiB | -0.1 % | 352.9 MiB | -10.4 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | +0.0 % | 70 ms | -12.5 % | 39.7 MiB | +0.2 % | 81.6 MiB | +0.3 % | 0.02 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -1.2 % | 21.7 ms | -0.3 % | 28.8 MiB | -0.0 % | 102.0 MiB | +10.1 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 ms | +0.7 % | 22.9 ms | -0.8 % | 24.2 MiB | +0.1 % | 100.8 MiB | +0.5 % | **0.84** |  |
| WideScan | hardwoodColumnar | 103 ms | -0.8 % | 207 ms | -2.4 % | 222.1 MiB | -0.5 % | 422.1 MiB | +5.3 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65 ms | -0.4 % | 404 ms | +0.2 % | 135.0 MiB | +0.0 % | 391.2 MiB | -4.1 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms | -0.2 % | 93 ms | -0.7 % | 84.0 MiB | +0.0 % | 143.3 MiB | +1.2 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.7 ms | +0.2 % | 121 ms | -1.4 % | 122.2 MiB | -0.0 % | 164.4 MiB | -3.2 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodDefault[selective]: wall_ms -21.8 % from a20a650f0 to c44bfa9db
- **improvement** FilterBenchmark.hardwoodRowReader[selective]: cpu_ms -7.5 % from c37196860 to 0aa844047
- **improvement** MixedReadBenchmark.hardwoodColumnIdTagsFiltered: alloc_bytes -65.0 %, cpu_ms -52.5 %, wall_ms -73.0 % from c37196860 to 163e440df
- **improvement** MixedReadBenchmark.hardwoodRowIdCityFiltered: wall_ms -63.8 % from c44bfa9db to 163e440df
- **improvement** NestedScanBenchmark.hardwoodRowReaderGeneric: wall_ms -8.4 % from 714f4834f to f5aefc0b6
