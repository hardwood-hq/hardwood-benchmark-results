# Nightly 2026-12-06

| | |
|---|---|
| Version | 1.1.0-main5bd56ab-SNAPSHOT |
| Commit | [5bd56abdc](https://github.com/hardwood-hq/hardwood/commit/5bd56abdc2414f43251519b197914a52f73ad1bc) |
| Run | 2026-12-06T03:01:29+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 53 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 215 ms | -0.2 % | 1,602 ms | -0.5 % | 369.6 MiB | -0.1 % | 166.1 MiB | +6.6 % | 0.56 |  |
| BinaryScan | hardwoodRowStrings | 1,003 ms | -0.1 % | 2,470 ms | +0.0 % | 767.4 MiB | -0.1 % | 290.3 MiB | -0.0 % | **0.97** |  |
| BloomFilter | hardwoodBloom[absent] | 0.405 ms | +0.4 % | 0.642 ms | +0.2 % | 39.5 KiB | +0.6 % | 71.4 MiB | -0.5 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.0 % | 52.3 ms | -0.3 % | 11.5 MiB | +0.3 % | 85.8 MiB | +5.3 % | 0.42 |  |
| DictionaryFilter | hardwoodRowLtWide | 45.3 ms | +6.3 % | 143 ms | +0.9 % | 32.9 MiB | -0.5 % | 103.0 MiB | +2.4 % | 0.28 |  |
| Filter | hardwoodDefault[matchAll] | 17.6 ms | +0.1 % | 90.3 ms | +0.0 % | 40.7 MiB | -0.1 % | 82.7 MiB | -2.6 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.66 ms | -6.9 % | 19.9 ms | -3.0 % | 6.0 MiB | -0.2 % | 77.3 MiB | +2.0 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.4 ms | -5.8 % | 97.9 ms | -4.3 % | 29.6 MiB | -0.1 % | 80.8 MiB | -0.6 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.03 ms | -0.5 % | 20 ms | -1.2 % | 5.4 MiB | -0.1 % | 74.9 MiB | +0.0 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.3 ms | -0.2 % | 49.6 ms | -0.5 % | 31.8 MiB | -0.0 % | 74.9 MiB | -0.3 % | **0.89** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.1 % | 54.7 ms | +0.7 % | 31.9 MiB | -0.1 % | 90.1 MiB | -1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 137 ms | -1.5 % | 876 ms | -1.4 % | 541.4 MiB | +0.1 % | 445.0 MiB | -8.9 % | 0.43 |  |
| FlatScan | hardwoodColumnar | 267 ms | -0.0 % | 1,052 ms | +1.2 % | 608.6 MiB | +0.0 % | 429.0 MiB | +6.1 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 438 ms | +2.6 % | 1,170 ms | +3.5 % | 294.7 MiB | +0.4 % | 1.8 GiB | +123.9 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.2 ms | -1.1 % | 148 ms | +1.3 % | 97.2 MiB | -0.1 % | 184.3 MiB | -0.2 % | 0.55 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | +1.1 % | 279 ms | +1.1 % | 99.2 MiB | -0.1 % | 216.9 MiB | +0.1 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.1 ms | -0.4 % | 609 ms | -0.1 % | 74.3 MiB | +0.0 % | 213.4 MiB | -1.5 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 ms | -0.0 % | 1,233 ms | -1.5 % | 170.4 MiB | -0.2 % | 246.5 MiB | -2.9 % | 0.78 |  |
| MixedRead | hardwoodColumnIdCity | 12.8 ms | -0.2 % | 65.3 ms | +0.0 % | 32.4 MiB | -0.1 % | 86.5 MiB | +0.7 % | **0.81** | not settled |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 ms | -21.4 % | 85.4 ms | -13.5 % | 44.2 MiB | -0.0 % | 95.9 MiB | +5.4 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 26.3 ms | -19.0 % | 170 ms | -23.7 % | 101.6 MiB | -0.6 % | 113.0 MiB | -12.7 % | 0.70 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.5 ms | -6.3 % | 175 ms | -27.0 % | 122.0 MiB | -0.6 % | 119.1 MiB | -5.1 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +1.9 % | 90.8 ms | -0.4 % | 29.6 MiB | +0.1 % | 100.9 MiB | -9.9 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | +0.5 % | 92.5 ms | -7.2 % | 29.3 MiB | -0.1 % | 96.5 MiB | -5.3 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | -0.8 % | 240 ms | -16.2 % | 83.8 MiB | -1.5 % | 104.6 MiB | -9.7 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 ms | -1.9 % | 201 ms | -21.6 % | 83.4 MiB | -2.4 % | 105.1 MiB | -15.1 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 93 ms | +0.1 % | 538 ms | +0.0 % | 268.7 MiB | +0.0 % | 196.3 MiB | +27.8 % | 0.67 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | -1.6 % | 570 ms | +0.0 % | 80.4 MiB | -0.2 % | 214.7 MiB | -17.1 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,676 ms | -1.1 % | 18,870 ms | -0.6 % | 6.2 GiB | +2.5 % | 223.3 MiB | +0.3 % | 0.30 |  |
| NestedScan | hardwoodRowReaderTyped | 136 ms | -15.2 % | 349 ms | -12.8 % | 120.5 MiB | -30.3 % | 383.1 MiB | -51.0 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 53.2 ms | +0.0 % | 361 ms | -0.4 % | 126.8 MiB | -0.0 % | 88.8 MiB | +2.3 % | 0.74 |  |
| NullableScan | hardwoodColumns[50] | 45.3 ms | -0.1 % | 277 ms | -0.3 % | 123.7 MiB | -0.1 % | 107.3 MiB | +6.6 % | **0.89** |  |
| OneBrc | hardwoodColumnIds | 1,307 ms | -0.6 % | 2,528 ms | -0.1 % | 1.1 GiB | -0.0 % | 144.6 MiB | -1.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | -0.1 % | 3,600 ms | +0.2 % | 1.1 GiB | -0.0 % | 893.4 MiB | +29.9 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 305 ms | -0.9 % | 155 ms | +37.8 % | 21.7 MiB | +0.4 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 113 ms | +1.9 % | 53 ms | +3.9 % | 7.2 MiB | -0.2 % | 73.8 MiB | +0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 496 ms | +2.3 % | 1,110 ms | +0.9 % | 468.2 MiB | +0.1 % | 190.6 MiB | -3.0 % | 0.23 |  |
| S3Scan | hardwoodProjectedScan | 175 ms | -0.2 % | 273 ms | +0.6 % | 105.5 MiB | +0.0 % | 128.5 MiB | -4.2 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 247 ms | +1.0 % | 642 ms | -8.0 % | 316.0 MiB | +0.0 % | 268.0 MiB | -23.3 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 308 ms | -0.8 % | 315 ms | -8.0 % | 39.6 MiB | -0.3 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14 ms | -4.0 % | 70.7 ms | -3.6 % | 27.6 MiB | -0.1 % | 84.9 MiB | +3.3 % | 0.63 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 ms | -0.4 % | 87.6 ms | +0.0 % | 21.8 MiB | -0.5 % | 90.8 MiB | -1.5 % | **0.82** |  |
| WideScan | hardwoodColumnar | 352 ms | +1.1 % | 580 ms | +1.2 % | 224.1 MiB | -2.2 % | 556.1 MiB | +11.0 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 102 ms | +0.3 % | 409 ms | -0.2 % | 81.5 MiB | -0.0 % | 140.1 MiB | +1.3 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 281 ms | +0.8 % | 618 ms | +2.5 % | 119.6 MiB | -0.0 % |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodColumnIdCityFiltered: cpu_ms -41.3 % from c37196860 to c44bfa9db
- **improvement** MixedReadBenchmark.hardwoodRowIdCity: alloc_bytes -74.7 %, cpu_ms -47.2 % from 29c1af9c1 to c37196860
- **improvement** MixedReadBenchmark.hardwoodRowIdCityFiltered: wall_ms -29.0 % from c44bfa9db to 163e440df
- **improvement** MixedReadBenchmark.hardwoodRowIdTagsFiltered: wall_ms -39.8 % from c44bfa9db to 163e440df
