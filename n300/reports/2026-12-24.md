# Nightly 2026-12-24

| | |
|---|---|
| Version | 1.2.0-main495da97-SNAPSHOT |
| Commit | [495da97b3](https://github.com/hardwood-hq/hardwood/commit/495da97b3ec46b7a19b8db2aadba663712e4fb43) |
| Run | 2026-12-24T03:02:10+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 221 ms | +0.8 % | 1,648 ms | +1.0 % | 369.6 MiB | -0.0 % | 163.7 MiB | +0.3 % | 0.52 |  |
| BinaryScan | hardwoodRowStrings | 1,003 ms | +0.3 % | 2,520 ms | +0.8 % | 767.2 MiB | -0.1 % | 291.3 MiB | -0.9 % | **0.95** |  |
| BloomFilter | hardwoodBloom[absent] | 0.399 ms | -0.0 % | 0.627 ms | +0.6 % | 39.7 KiB | +1.2 % | 71.5 MiB | -0.0 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.2 ms | +0.6 % | 52.9 ms | +1.0 % | 11.5 MiB | -0.1 % | 80.5 MiB | +0.9 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42 ms | -2.3 % | 138 ms | -2.3 % | 32.7 MiB | -1.2 % | 91.1 MiB | -9.9 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | +0.3 % | 86.7 ms | -0.6 % | 40.7 MiB | +0.0 % | 86.0 MiB | +1.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.7 ms | -0.0 % | 21.1 ms | +1.2 % | 6.0 MiB | -0.1 % | 76.4 MiB | -0.3 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.1 ms | +0.0 % | 99.3 ms | +0.4 % | 29.6 MiB | +0.0 % | 78.3 MiB | +0.0 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.01 ms | -0.1 % | 20.2 ms | -0.3 % | 5.4 MiB | +0.0 % | 76.2 MiB | +2.6 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | +0.9 % | 51.8 ms | +2.3 % | 31.8 MiB | +0.0 % | 75.1 MiB | +0.2 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | +0.3 % | 56.1 ms | -0.7 % | 31.9 MiB | -0.0 % | 91.1 MiB | +0.5 % | **0.95** |  |
| FlatScan | columnarDrain | 133 ms | +1.7 % | 889 ms | +2.4 % | 542.3 MiB | +0.2 % | 429.2 MiB | +0.9 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 256 ms | +1.0 % | 1,048 ms | +1.2 % | 609.1 MiB | -0.1 % | 409.2 MiB | +4.6 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 381 ms | -0.5 % | 1,093 ms | -0.3 % | 292.5 MiB | +0.3 % | 875.1 MiB | -6.7 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.2 ms | +1.1 % | 139 ms | +2.7 % | 95.9 MiB | -0.0 % | 192.0 MiB | +2.7 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 ms | +0.2 % | 278 ms | -0.6 % | 99.2 MiB | -0.0 % | 220.0 MiB | +2.0 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.9 ms | -0.6 % | 608 ms | -0.4 % | 74.4 MiB | +0.1 % |  |  | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 189 ms | -3.7 % | 1,177 ms | -4.9 % | 171.2 MiB | +0.3 % | 257.6 MiB | +2.0 % | 0.78 |  |
| MixedRead | hardwoodColumnIdCity | 12.2 ms | +0.7 % | 62.1 ms | -0.2 % | 32.4 MiB | -0.0 % | 85.1 MiB | -3.1 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 18.9 ms | -3.7 % | 74.9 ms | -6.7 % | 35.2 MiB | -20.3 % | 103.9 MiB | +7.1 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.4 ms | -1.2 % | 161 ms | -3.6 % | 101.1 MiB | -0.4 % | 116.1 MiB | +6.7 % | 0.74 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60 ms | +0.5 % | 171 ms | -3.0 % | 112.1 MiB | -7.0 % | 134.5 MiB | +14.1 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 41.5 ms | +4.1 % | 92 ms | +1.8 % | 29.7 MiB | +0.3 % | 92.7 MiB | -8.0 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.6 ms | +0.6 % | 94.3 ms | -0.8 % | 29.4 MiB | -0.0 % | 97.4 MiB | -0.8 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -2.0 % | 231 ms | -2.1 % | 82.2 MiB | -0.6 % | 116.1 MiB | +6.5 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 ms | +0.0 % | 202 ms | -0.4 % | 82.8 MiB | -0.1 % | 118.8 MiB | -1.0 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 91.9 ms | +0.0 % | 538 ms | +0.4 % | 268.1 MiB | -0.1 % | 136.6 MiB | -24.0 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 170 ms | +0.0 % | 578 ms | +0.9 % | 80.3 MiB | -0.2 % | 224.1 MiB | -4.9 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,474 ms | -1.0 % | 18,500 ms | +0.0 % | 6.2 GiB | +0.0 % | 231.9 MiB | -6.0 % | 0.34 |  |
| NestedScan | hardwoodRowReaderGeneric | 373 ms | -4.7 % | 833 ms | -3.1 % | 308.1 MiB | -0.0 % | 803.1 MiB | +0.4 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 333 ms | -19.6 % | 770 ms | -11.2 % | 255.7 MiB | +0.2 % | 671.1 MiB | -0.9 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.5 ms | +0.7 % | 332 ms | +0.2 % | 126.7 MiB | -0.0 % | 84.6 MiB | -2.5 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45 ms | +0.3 % | 246 ms | -0.2 % | 123.8 MiB | +0.0 % | 125.3 MiB | -0.3 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,321 ms | +1.0 % | 2,532 ms | +0.5 % | 1.1 GiB | +0.0 % | 143.6 MiB | -1.2 % | **0.98** |  |
| OneBrc | hardwoodColumnSplits | 495 ms | +0.9 % | 3,596 ms | +0.9 % | 1.1 GiB | -0.0 % | 634.9 MiB | -26.7 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 315 ms | +1.7 % | 110 ms | +0.0 % | 21.6 MiB | -0.2 % | 73.4 MiB | +0.1 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | +0.4 % | 55 ms | +0.0 % | 7.2 MiB | -0.0 % | 73.8 MiB | -0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 513 ms | -0.7 % | 1,115 ms | +4.5 % | 468.3 MiB | +0.0 % | 202.1 MiB | +4.1 % | 0.23 |  |
| S3Scan | hardwoodProjectedScan | 173 ms | -0.9 % | 282 ms | +1.2 % | 105.6 MiB | +0.0 % | 123.3 MiB | -2.9 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 248 ms | +0.5 % | 758 ms | +12.1 % | 370.5 MiB | +17.2 % | 309.8 MiB | +2.9 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 309 ms | +0.0 % | 375 ms | +12.8 % | 39.6 MiB | -0.5 % |  |  | 0.06 |  |
| ScatteredFilter | hardwoodColumns | 125 ms |  | 950 ms |  | 27.2 MiB |  | 111.9 MiB |  | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | -2.0 % | 71.4 ms | -2.2 % | 26.2 MiB | -4.8 % | 88.9 MiB | +6.0 % | 0.62 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | +0.8 % | 86.8 ms | +0.1 % | 21.9 MiB | -0.1 % | 86.3 MiB | +1.5 % | **0.81** |  |
| WideScan | hardwoodColumnar | 358 ms | +1.3 % | 593 ms | +1.7 % | 225.2 MiB | +0.9 % | 652.1 MiB | +20.8 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 261 ms | -3.4 % | 1,175 ms | -5.8 % | 132.4 MiB | +0.6 % | 421.3 MiB | +0.6 % | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 95.6 ms | -1.2 % | 395 ms | -1.4 % | 79.9 MiB | -1.8 % | 139.3 MiB | -0.5 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 232 ms | +0.4 % | 504 ms | -0.2 % | 118.2 MiB | -0.0 % | 143.9 MiB | -13.9 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodColumnIdCityFiltered: alloc_bytes -20.3 % from db44d4fd0 to 495da97b3
- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: cpu_ms -6.2 %, wall_ms -3.7 % from 1ce84bf4b to 664981619
