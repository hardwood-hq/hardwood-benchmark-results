# Nightly 2026-12-23

| | |
|---|---|
| Version | 1.2.0-maindb44d4f-SNAPSHOT |
| Commit | [db44d4fd0](https://github.com/hardwood-hq/hardwood/commit/db44d4fd0be1608f14b680cfb86392b3536d2513) |
| Run | 2026-12-23T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 51 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | -0.2 % | 357 ms | +1.3 % | 388.8 MiB | +0.0 % | 187.4 MiB | -1.5 % | **0.94** |  |
| BinaryScan | hardwoodRowStrings | 223 ms | -0.1 % | 574 ms | +1.1 % | 785.5 MiB | -0.1 % | 255.6 MiB | -8.9 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0976 ms | +0.2 % | 0.166 ms | +0.5 % | 39.4 KiB | +0.0 % | 72.1 MiB | +0.2 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.21 ms | +0.6 % | 15.3 ms | +5.8 % | 13.9 MiB | +0.8 % | 87.6 MiB | -1.1 % | 0.52 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.7 ms | -2.9 % | 37.2 ms | -1.5 % | 38.0 MiB | +0.0 % | 112.5 MiB | -0.6 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.85 ms | -0.2 % | 30.5 ms | -0.2 % | 41.9 MiB | -0.0 % | 96.7 MiB | +2.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.3 % | 5.08 ms | -1.0 % | 6.8 MiB | -0.2 % | 78.0 MiB | +0.5 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.19 ms | +0.3 % | 30.7 ms | +0.0 % | 30.8 MiB | -0.0 % | 118.0 MiB | -9.3 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.26 ms | -1.7 % | 5.27 ms | -2.1 % | 6.0 MiB | -0.8 % | 76.0 MiB | -0.0 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | +0.3 % | 14.5 ms | -0.6 % | 31.8 MiB | -0.0 % | 89.2 MiB | +1.9 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.55 ms | -0.7 % | 15.2 ms | +2.3 % | 31.9 MiB | +0.0 % | 91.6 MiB | +4.4 % | **0.96** |  |
| FlatScan | columnarDrain | 29.7 ms | -0.7 % | 322 ms | -0.1 % | 557.6 MiB | +0.0 % | 555.2 MiB | +1.9 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.6 ms | +0.9 % | 338 ms | +0.0 % | 625.3 MiB | +0.0 % | 475.0 MiB | +0.5 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 86.3 ms | +1.0 % | 370 ms | +1.4 % | 313.2 MiB | +0.1 % | 1.9 GiB | +220.8 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 ms | -0.5 % | 41.7 ms | -0.5 % | 96.7 MiB | +0.0 % | 245.3 MiB | -0.6 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 ms | -0.3 % | 71.9 ms | -0.4 % | 93.6 MiB | +0.0 % | 251.8 MiB | -0.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.2 ms | -1.9 % | 159 ms | -0.2 % | 79.8 MiB | -0.0 % | 287.6 MiB | -1.6 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30 ms | +1.5 % | 285 ms | -4.1 % | 200.4 MiB | -0.0 % | 332.2 MiB | +0.3 % | 0.72 |  |
| MixedRead | hardwoodColumnIdCity | 2.96 ms | -0.2 % | 22.9 ms | +1.0 % | 32.4 MiB | -0.0 % | 97.2 MiB | +0.5 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.45 ms | -0.6 % | 28.2 ms | -0.4 % | 44.2 MiB | -0.0 % | 102.4 MiB | -1.1 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.1 ms | +0.3 % | 61.6 ms | +0.7 % | 97.4 MiB | -0.3 % | 135.6 MiB | +9.2 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 ms | -2.0 % | 56.7 ms | +0.8 % | 120.2 MiB | +0.0 % | 125.1 MiB | +0.3 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 8.56 ms | -0.0 % | 26.5 ms | +1.3 % | 30.3 MiB | +0.0 % | 105.5 MiB | -8.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 ms | -0.2 % | 29.2 ms | +0.6 % | 30.4 MiB | -0.1 % | 106.6 MiB | +0.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.4 ms | -0.2 % | 81.1 ms | +0.5 % | 82.6 MiB | +0.0 % | 111.8 MiB | -8.6 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 ms | -0.6 % | 71.7 ms | +2.0 % | 83.0 MiB | +0.2 % | 134.5 MiB | +4.8 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.1 % | 202 ms | +0.0 % | 270.1 MiB | +0.0 % | 422.5 MiB | +0.8 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.2 ms | -0.2 % | 220 ms | -0.4 % | 83.0 MiB | +0.1 % | 244.0 MiB | +5.7 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 497 ms | -0.5 % | 5,694 ms | -0.3 % | 6.3 GiB | -0.0 % | 360.8 MiB | +2.5 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 98.5 ms | -3.8 % | 250 ms | -2.0 % | 315.1 MiB | -0.1 % | 416.7 MiB | -0.5 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 101 ms | -4.5 % | 247 ms | -2.8 % | 262.4 MiB | +0.1 % | 430.4 MiB | +23.6 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.4 % | 103 ms | +1.4 % | 130.5 MiB | -0.0 % | 107.8 MiB | -1.6 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12 ms | -0.7 % | 79.9 ms | +0.6 % | 126.2 MiB | +0.0 % | 144.7 MiB | -2.0 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.1 % | 650 ms | +0.0 % | 1.1 GiB | -0.0 % | 151.6 MiB | -0.9 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.0 % | 1,186 ms | +0.2 % | 1.2 GiB | -0.0 % | 646.3 MiB | -26.8 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.1 % | 30 ms | +0.0 % | 21.6 MiB | +0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85 ms | +0.0 % | 22.5 ms | -3.6 % | 7.1 MiB | +0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 181 ms | -0.6 % | 253 ms | +2.7 % | 476.9 MiB | +0.2 % | 195.6 MiB | -4.2 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.7 % | 64.4 ms | +3.6 % | 105.8 MiB | -0.1 % | 128.6 MiB | -4.8 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | -0.3 % | 209 ms | -1.6 % | 340.3 MiB | +0.0 % | 370.5 MiB | -3.0 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | -0.1 % | 72 ms | +0.0 % | 39.6 MiB | +0.0 % | 82.8 MiB | +0.5 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.26 ms | +0.9 % | 21.7 ms | +0.4 % | 28.8 MiB | -0.0 % | 94.2 MiB | +1.4 % | 0.69 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | +0.1 % | 23.1 ms | +0.4 % | 24.2 MiB | -0.0 % | 123.9 MiB | +28.0 % | **0.84** |  |
| WideScan | hardwoodColumnar | 102 ms | -1.6 % | 210 ms | -0.5 % | 222.2 MiB | +0.0 % | 348.5 MiB | -16.3 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.4 ms | -0.2 % | 379 ms | -4.3 % | 135.7 MiB | +0.5 % | 407.5 MiB | -2.4 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.1 ms | -1.3 % | 90 ms | -1.5 % | 82.5 MiB | -1.8 % | 140.4 MiB | +0.6 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 53.7 ms | +0.4 % | 113 ms | -0.5 % | 120.7 MiB | +0.0 % | 157.6 MiB | +0.8 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
