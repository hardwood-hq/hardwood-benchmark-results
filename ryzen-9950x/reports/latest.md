# Nightly 2026-12-06

| | |
|---|---|
| Version | 1.1.0-main5bd56ab-SNAPSHOT |
| Commit | [5bd56abdc](https://github.com/hardwood-hq/hardwood/commit/5bd56abdc2414f43251519b197914a52f73ad1bc) |
| Run | 2026-12-06T03:00:52+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 47 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.5 ms | -0.1 % | 357 ms | +0.3 % | 388.6 MiB | +0.0 % | 166.9 MiB | -8.7 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | -0.2 % | 574 ms | -0.3 % | 786.5 MiB | +0.1 % | 279.5 MiB | -2.1 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0984 ms | +0.2 % | 0.165 ms | -0.7 % | 39.7 KiB | +0.7 % | 71.9 MiB | +0.2 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.37 ms | +0.4 % | 15.2 ms | +2.5 % | 14.4 MiB | +0.3 % | 91.5 MiB | +1.5 % | 0.57 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +0.5 % | 38.4 ms | +2.4 % | 38.1 MiB | -0.1 % | 114.9 MiB | +1.3 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | -0.0 % | 30.5 ms | -0.2 % | 41.9 MiB | -0.1 % | 94.6 MiB | +0.2 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -8.0 % | 5.09 ms | -2.3 % | 6.7 MiB | -0.9 % | 77.4 MiB | -0.6 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.3 % | 30.7 ms | -0.3 % | 30.8 MiB | -0.1 % | 130.1 MiB | +13.6 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.31 ms | +2.7 % | 5.33 ms | -0.2 % | 6.1 MiB | +1.7 % | 76.2 MiB | -0.1 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | +0.3 % | 14.6 ms | -0.6 % | 31.8 MiB | -0.0 % | 87.4 MiB | -0.3 % | **0.93** |  |
| FixedSizeListScan | rowFast[768] | 4.59 ms | +0.3 % | 15 ms | -0.0 % | 31.9 MiB | -0.1 % | 92.5 MiB | +8.1 % | **0.97** |  |
| FlatScan | columnarDrain | 31.3 ms | +0.1 % | 326 ms | +0.2 % | 558.1 MiB | +0.0 % | 545.2 MiB | +2.3 % | 0.45 |  |
| FlatScan | hardwoodColumnar | 58.9 ms | +0.7 % | 343 ms | +0.7 % | 624.1 MiB | -0.0 % | 438.6 MiB | -0.6 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 88 ms | +0.5 % | 365 ms | +0.5 % | 312.2 MiB | -0.1 % | 603.7 MiB | -30.4 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.03 ms | -2.0 % | 43.3 ms | -2.7 % | 98.0 MiB | -0.1 % | 246.4 MiB | -0.4 % | 0.74 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.43 ms | -0.7 % | 71.4 ms | -0.6 % | 93.6 MiB | -0.1 % | 249.8 MiB | +0.7 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.3 ms | -0.9 % | 165 ms | +1.2 % | 79.9 MiB | +0.2 % | 294.5 MiB | +2.3 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 ms | +0.2 % | 291 ms | -1.0 % | 199.7 MiB | -0.3 % | 328.1 MiB | -1.3 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.03 ms | +0.2 % | 23.5 ms | -0.8 % | 32.4 MiB | -0.1 % | 98.8 MiB | +2.2 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.54 ms | -11.9 % | 27.9 ms | -3.8 % | 44.2 MiB | -0.0 % | 101.4 MiB | +4.7 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.19 ms | -7.5 % | 61.5 ms | -18.8 % | 97.6 MiB | -2.1 % | 117.6 MiB | -16.5 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.8 ms | -4.0 % | 56.3 ms | -22.1 % | 120.2 MiB | -2.6 % | 122.2 MiB | -14.8 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 8.57 ms | +2.0 % | 26.4 ms | +0.1 % | 30.3 MiB | +0.1 % | 105.4 MiB | -9.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.19 ms | +1.9 % | 29.3 ms | +0.3 % | 30.5 MiB | +0.2 % | 107.1 MiB | -1.1 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.6 ms | -1.1 % | 80.4 ms | -21.9 % | 82.7 MiB | -2.0 % | 111.5 MiB | -26.2 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.5 ms | -2.2 % | 70.3 ms | -21.9 % | 83.0 MiB | -2.0 % | 122.3 MiB | -12.8 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28 ms | -0.2 % | 203 ms | +0.1 % | 270.1 MiB | +0.0 % | 423.2 MiB | +1.2 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.8 % | 221 ms | +0.0 % | 83.1 MiB | +0.1 % | 219.0 MiB | -6.6 % | **0.85** |  |
| NestedColumnScan | hardwoodColumnReaders | 522 ms | -0.2 % | 5,658 ms | +2.2 % | 6.2 GiB | +2.6 % | 316.1 MiB | +2.4 % | 0.48 |  |
| NestedScan | hardwoodRowReaderTyped | 31.6 ms | -21.9 % | 94.4 ms | -23.1 % | 119.1 MiB | -32.0 % | 118.4 MiB | -66.0 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.1 % | 108 ms | -0.7 % | 130.5 MiB | -0.1 % | 111.4 MiB | -0.5 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.0 % | 86.3 ms | -0.1 % | 126.2 MiB | -0.1 % | 147.5 MiB | -0.5 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -2.1 % | 646 ms | -1.2 % | 1.1 GiB | -0.0 % | 154.9 MiB | +0.8 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.8 ms | +0.3 % | 1,185 ms | +0.1 % | 1.2 GiB | -0.0 % | 1.2 GiB | +12.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.1 % | 27.5 ms | -8.3 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85.5 ms | +0.5 % | 22.5 ms | -3.6 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 182 ms | +0.7 % | 258 ms | +5.4 % | 476.2 MiB | +0.1 % | 196.2 MiB | -1.9 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.4 % | 64.4 ms | +1.8 % | 105.8 MiB | -0.2 % | 131.6 MiB | -4.0 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 ms | -0.1 % | 209 ms | +0.0 % | 340.3 MiB | +0.0 % | 400.7 MiB | +10.1 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 213 ms | +0.2 % | 80 ms | +8.1 % | 39.5 MiB | -0.7 % | 83.4 MiB | +0.3 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 ms | -3.6 % | 21.8 ms | +0.3 % | 28.8 MiB | -0.1 % | 91.8 MiB | +1.2 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.68 ms | -0.8 % | 23.2 ms | -0.1 % | 24.1 MiB | -0.4 % | 100.8 MiB | +3.0 % | **0.84** |  |
| WideScan | hardwoodColumnar | 106 ms | +5.2 % | 215 ms | +4.6 % | 222.9 MiB | -2.2 % | 348.5 MiB | +19.7 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms | +0.0 % | 94.7 ms | +0.3 % | 83.8 MiB | +0.0 % | 139.8 MiB | -2.2 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.7 ms | +0.1 % | 123 ms | -0.5 % | 122.2 MiB | +0.0 % | 183.1 MiB | +9.3 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodColumnIdCityFiltered: wall_ms -72.6 % from c37196860 to 163e440df
- **improvement** MixedReadBenchmark.hardwoodColumnIdTags: cpu_ms -49.0 % from cb41af6d0 to fe06a5d09
- **improvement** MixedReadBenchmark.hardwoodRowIdCity: alloc_bytes -74.1 % from 29c1af9c1 to c37196860
