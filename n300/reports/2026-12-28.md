# Nightly 2026-12-28

| | |
|---|---|
| Version | 1.2.0-main2f9b5a5-SNAPSHOT |
| Commit | [2f9b5a58e](https://github.com/hardwood-hq/hardwood/commit/2f9b5a58e23d4e474bc152e5021cfe641426a9d6) |
| Run | 2026-12-28T03:02:02+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | -0.3 % | 1,624 ms | +0.1 % | 369.4 MiB | -0.1 % | 164.0 MiB | -6.5 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 997 ms | -0.5 % | 2,510 ms | +0.4 % | 767.9 MiB | -0.1 % | 292.7 MiB | +0.8 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.402 ms | +0.6 % | 0.637 ms | +1.4 % | 39.6 KiB | -0.2 % | 71.6 MiB | +0.0 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.4 % | 52.5 ms | +0.2 % | 11.5 MiB | -0.3 % | 76.3 MiB | -4.2 % | 0.41 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.5 ms | +0.6 % | 142 ms | +0.0 % | 33.1 MiB | +1.0 % | 96.1 MiB | +0.5 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | +0.2 % | 88.9 ms | +0.4 % | 40.7 MiB | +0.0 % | 86.8 MiB | +2.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.74 ms | -2.6 % | 20.9 ms | -1.0 % | 6.0 MiB | +0.0 % | 76.6 MiB | +0.4 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.4 ms | +0.6 % | 102 ms | +2.2 % | 29.6 MiB | +0.0 % | 76.4 MiB | -2.4 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.11 ms | +0.9 % | 20.2 ms | +0.3 % | 5.4 MiB | +0.0 % | 73.8 MiB | -3.2 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | -1.1 % | 51.8 ms | -0.0 % | 31.8 MiB | +0.0 % | 75.5 MiB | +1.1 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | -0.2 % | 56.7 ms | -0.6 % | 31.9 MiB | -0.0 % | 91.6 MiB | +0.6 % | **0.94** |  |
| FlatScan | columnarDrain | 134 ms | +1.2 % | 879 ms | -0.1 % | 540.7 MiB | -0.2 % | 416.5 MiB | -3.0 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 255 ms | +0.3 % | 1,048 ms | +0.0 % | 608.6 MiB | -0.1 % | 383.7 MiB | -2.2 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 383 ms | -3.2 % | 1,103 ms | -0.6 % | 290.7 MiB | -0.3 % | 684.7 MiB | -57.1 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.2 ms | -0.3 % | 139 ms | +2.2 % | 95.9 MiB | +0.0 % | 184.0 MiB | -2.4 % | 0.56 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | -0.1 % | 283 ms | +1.5 % | 99.3 MiB | +0.0 % | 218.2 MiB | +0.8 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98 ms | -0.9 % | 605 ms | -0.4 % | 75.5 MiB | +1.6 % | 226.3 MiB | +1.8 % | **0.81** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 184 ms | -2.9 % | 1,188 ms | -0.3 % | 178.7 MiB | +4.4 % | 254.0 MiB | -0.8 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 12.3 ms | +0.5 % | 62.4 ms | -0.6 % | 32.4 MiB | +0.0 % | 88.3 MiB | +2.0 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 18.9 ms | -0.3 % | 74.8 ms | -1.0 % | 35.1 MiB | -0.4 % | 98.8 MiB | -0.8 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.6 ms | -0.4 % | 164 ms | -1.4 % | 100.6 MiB | -0.6 % | 110.7 MiB | -0.6 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.5 ms | -0.6 % | 169 ms | -4.0 % | 112.2 MiB | -0.4 % | 119.9 MiB | -3.5 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41.4 ms | -0.2 % | 90.8 ms | -0.4 % | 29.7 MiB | -0.1 % | 91.1 MiB | -2.4 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 37 ms | +1.0 % | 97.5 ms | +2.2 % | 29.4 MiB | +0.0 % | 98.1 MiB | -2.7 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -0.0 % | 230 ms | -0.5 % | 82.1 MiB | -0.7 % | 107.9 MiB | -2.0 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.5 ms | +0.1 % | 201 ms | -0.5 % | 83.4 MiB | +1.5 % | 125.9 MiB | +6.0 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 94.6 ms | -0.4 % | 541 ms | +0.3 % | 268.8 MiB | +0.2 % | 156.9 MiB | -4.1 % | 0.70 |  |
| NarrowScan | hardwoodRowReaderIndexed | 173 ms | +1.7 % | 572 ms | -1.2 % | 80.7 MiB | +0.4 % | 210.6 MiB | -6.0 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,507 ms | +0.6 % | 18,660 ms | +0.3 % | 6.2 GiB | +0.1 % | 245.0 MiB | +5.7 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 374 ms | -0.2 % | 840 ms | -1.9 % | 308.2 MiB | -0.1 % | 722.1 MiB | -3.6 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 335 ms | +0.4 % | 802 ms | +1.9 % | 256.0 MiB | +0.2 % | 624.1 MiB | +8.7 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 49.2 ms | +1.0 % | 337 ms | +1.3 % | 126.8 MiB | -0.0 % | 86.2 MiB | -1.7 % | **0.82** |  |
| NullableScan | hardwoodColumns[50] | 44.9 ms | -0.1 % | 247 ms | +0.4 % | 123.8 MiB | +0.0 % | 123.9 MiB | +1.7 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,308 ms | -0.6 % | 2,518 ms | -0.6 % | 1.1 GiB | -0.0 % | 141.1 MiB | -2.6 % | **0.98** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | +0.5 % | 3,564 ms | -0.5 % | 1.1 GiB | -0.0 % | 909.4 MiB | +20.4 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 287 ms | +0.2 % | 145 ms | +28.9 % | 21.7 MiB | +0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.7 ms | -0.1 % | 64.5 ms | +9.2 % | 7.1 MiB | +0.4 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 361 ms | -1.7 % | 1,023 ms | -7.8 % | 466.2 MiB | -0.2 % | 193.6 MiB | +9.7 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 155 ms | +0.3 % | 251 ms | +0.0 % | 104.6 MiB | -0.0 % | 137.9 MiB | -5.3 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 192 ms | +0.1 % | 705 ms | -0.6 % | 370.5 MiB | -0.0 % | 338.6 MiB | +8.3 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 273 ms | +0.1 % | 328 ms | -12.7 % | 39.8 MiB | +0.1 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 126 ms | +0.5 % | 951 ms | +0.0 % | 27.4 MiB | +0.9 % | 93.2 MiB | -17.9 % | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | -0.5 % | 72.6 ms | +0.6 % | 26.3 MiB | -0.1 % | 88.3 MiB | +0.3 % | 0.62 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.1 ms | +2.0 % | 89.7 ms | +2.5 % | 21.9 MiB | +0.4 % | 93.6 MiB | +2.2 % | **0.82** |  |
| WideScan | hardwoodColumnar | 366 ms | +2.1 % | 610 ms | +2.8 % | 224.9 MiB | -0.1 % | 569.9 MiB | +14.6 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 253 ms | -2.9 % | 1,175 ms | -0.4 % | 133.3 MiB | +0.7 % | 413.9 MiB | -1.7 % | 0.61 |  |
| Write | hardwoodColumnar[ZSTD] | 95.1 ms | -0.6 % | 399 ms | -0.5 % | 80.2 MiB | +0.2 % | 139.4 MiB | +0.0 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 224 ms | -2.7 % | 488 ms | -3.2 % | 118.7 MiB | +0.4 % | 145.9 MiB | -3.7 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
