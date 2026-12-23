# Nightly 2026-12-23

| | |
|---|---|
| Version | 1.2.0-maindb44d4f-SNAPSHOT |
| Commit | [db44d4fd0](https://github.com/hardwood-hq/hardwood/commit/db44d4fd0be1608f14b680cfb86392b3536d2513) |
| Run | 2026-12-23T03:02:16+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 58 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 216 ms | -1.8 % | 1,612 ms | -1.2 % | 369.6 MiB | +0.0 % | 175.3 MiB | +7.3 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,000 ms | +0.0 % | 2,500 ms | -0.4 % | 769.6 MiB | +0.2 % | 297.4 MiB | +1.4 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.398 ms | -0.2 % | 0.622 ms | -0.2 % | 39.2 KiB | -0.1 % | 71.9 MiB | +0.6 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.1 % | 52.4 ms | +0.0 % | 11.5 MiB | -0.3 % | 82.5 MiB | +3.4 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.3 ms | -3.4 % | 139 ms | -1.5 % | 33.1 MiB | +0.0 % | 92.3 MiB | -8.7 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -0.2 % | 86.9 ms | -0.4 % | 40.7 MiB | +0.0 % | 84.7 MiB | -0.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.64 ms | -1.2 % | 19.8 ms | -5.4 % | 6.0 MiB | +0.2 % | 77.3 MiB | +0.9 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37 ms | -0.2 % | 98.9 ms | +0.4 % | 29.6 MiB | +0.0 % | 112.6 MiB | +46.0 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 6.09 ms | +1.2 % | 20.5 ms | +1.5 % | 5.3 MiB | +0.1 % | 77.0 MiB | +3.7 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | +0.3 % | 50.6 ms | +0.0 % | 31.8 MiB | +0.0 % | 74.0 MiB | -10.8 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.7 ms | +0.4 % | 56.5 ms | +1.1 % | 31.9 MiB | +0.0 % | 91.6 MiB | +1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 131 ms | -0.3 % | 865 ms | -0.3 % | 541.8 MiB | +0.1 % | 431.1 MiB | +1.3 % | 0.27 |  |
| FlatScan | hardwoodColumnar | 255 ms | +0.4 % | 1,035 ms | +0.0 % | 609.5 MiB | +0.1 % | 381.1 MiB | -4.5 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 380 ms | -0.9 % | 1,073 ms | -2.1 % | 291.5 MiB | +0.1 % | 854.4 MiB | -51.8 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.9 ms | -0.6 % | 136 ms | +0.4 % | 95.9 MiB | +0.0 % | 185.6 MiB | -1.0 % | 0.56 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54 ms | -0.1 % | 280 ms | +0.4 % | 99.2 MiB | -0.0 % | 215.6 MiB | -0.3 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.6 ms | -0.9 % | 613 ms | +0.3 % | 74.3 MiB | +0.0 % | 224.8 MiB | +4.4 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 196 ms | -0.5 % | 1,237 ms | +0.3 % | 170.8 MiB | +0.1 % | 252.6 MiB | -0.1 % | 0.79 |  |
| MixedRead | hardwoodColumnIdCity | 12.1 ms | -0.4 % | 61.8 ms | -1.2 % | 32.4 MiB | +0.0 % | 88.8 MiB | +2.1 % | **0.82** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19.6 ms | -0.6 % | 82.9 ms | +6.7 % | 44.2 MiB | -0.0 % | 96.4 MiB | -1.4 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.7 ms | -1.1 % | 167 ms | -0.6 % | 101.2 MiB | -0.3 % | 108.8 MiB | -3.0 % | 0.70 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.7 ms | -0.1 % | 178 ms | +1.0 % | 120.6 MiB | +0.0 % | 117.9 MiB | +2.5 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +0.2 % | 90.4 ms | +0.0 % | 29.6 MiB | -0.0 % | 98.9 MiB | -2.2 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | -0.1 % | 95 ms | +0.4 % | 29.4 MiB | +0.0 % | 97.6 MiB | -1.2 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | +0.3 % | 240 ms | +1.6 % | 82.7 MiB | -0.2 % | 110.1 MiB | +2.9 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.6 ms | +0.3 % | 203 ms | +0.0 % | 82.9 MiB | +0.2 % | 118.0 MiB | -6.8 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 95 ms | +3.5 % | 538 ms | +0.7 % | 268.4 MiB | +0.0 % | 183.1 MiB | +9.8 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 170 ms | +0.2 % | 577 ms | +0.9 % | 80.4 MiB | -0.2 % | 235.2 MiB | -6.6 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,489 ms | -0.5 % | 18,510 ms | +0.1 % | 6.2 GiB | +0.0 % | 247.8 MiB | +2.6 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 375 ms | -4.3 % | 840 ms | -2.7 % | 308.1 MiB | -0.1 % | 800.1 MiB | +2.2 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 394 ms | -5.3 % | 870 ms | +0.4 % | 255.3 MiB | -0.0 % | 642.1 MiB | -6.1 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.3 ms | +0.4 % | 331 ms | -0.1 % | 126.8 MiB | +0.1 % | 87.7 MiB | +2.0 % | **0.84** |  |
| NullableScan | hardwoodColumns[50] | 44.8 ms | -0.2 % | 246 ms | -0.4 % | 123.7 MiB | -0.0 % | 121.9 MiB | -5.8 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,316 ms | +0.7 % | 2,538 ms | +0.7 % | 1.1 GiB | -0.0 % | 141.9 MiB | -2.6 % | **0.98** |  |
| OneBrc | hardwoodColumnSplits | 490 ms | -0.6 % | 3,557 ms | -0.7 % | 1.1 GiB | +0.0 % | 740.4 MiB | -14.5 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 310 ms | -0.1 % | 162 ms | +47.7 % | 21.7 MiB | +0.4 % | 73.1 MiB | -0.3 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | +0.1 % | 53.3 ms | -3.0 % | 7.2 MiB | -0.3 % | 74.0 MiB | -0.0 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 528 ms | +4.9 % | 987 ms | -7.5 % | 469.1 MiB | +0.2 % | 206.6 MiB | +6.5 % | 0.22 |  |
| S3Scan | hardwoodProjectedScan | 174 ms | -0.6 % | 278 ms | +1.2 % | 105.5 MiB | -0.1 % | 121.1 MiB | -4.7 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 247 ms | +1.1 % | 676 ms | -2.3 % | 316.1 MiB | -0.0 % | 363.9 MiB | +21.1 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 307 ms | -0.7 % | 332 ms | +2.3 % | 39.9 MiB | +0.4 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 ms | +1.5 % | 73 ms | +0.0 % | 27.6 MiB | +0.0 % | 81.6 MiB | -2.8 % | 0.60 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 ms | -0.8 % | 86.7 ms | -0.1 % | 22.0 MiB | +0.7 % | 87.5 MiB | +6.1 % | **0.82** |  |
| WideScan | hardwoodColumnar | 354 ms | +0.2 % | 583 ms | +0.0 % | 223.6 MiB | +0.3 % | 562.8 MiB | +6.6 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 260 ms | -3.8 % | 1,185 ms | -5.3 % | 132.2 MiB | +0.6 % | 430.9 MiB | +4.6 % | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 96.1 ms | -1.0 % | 398 ms | -2.2 % | 80.0 MiB | -1.8 % | 139.4 MiB | -0.9 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 232 ms | +0.8 % | 508 ms | +1.2 % | 118.3 MiB | +0.1 % | 181.9 MiB | +19.5 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** S3ScanBenchmark.hardwoodMultiFileScan: wall_ms +7.0 % from 271778eef to 1ce84bf4b; side by side wall_ms -6.1 %
