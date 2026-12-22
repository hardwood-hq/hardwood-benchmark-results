# Nightly 2026-12-22

| | |
|---|---|
| Version | 1.1.0-main6649816-SNAPSHOT |
| Commit | [664981619](https://github.com/hardwood-hq/hardwood/commit/66498161922d13ac627582a7e8f0a0a88fc8e205) |
| Run | 2026-12-22T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 56 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.8 ms | +0.5 % | 352 ms | -0.1 % | 388.7 MiB | +0.0 % | 171.4 MiB | -11.1 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 224 ms | +0.4 % | 570 ms | +0.4 % | 786.1 MiB | -0.0 % | 293.7 MiB | +4.8 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0965 ms | -1.0 % | 0.165 ms | +0.4 % | 39.6 KiB | +0.5 % | 71.7 MiB | -0.4 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.19 ms | -0.4 % | 14.5 ms | +0.4 % | 13.8 MiB | +0.5 % | 88.6 MiB | -2.7 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | -0.2 % | 37.7 ms | -0.2 % | 38.0 MiB | -0.1 % | 113.3 MiB | +0.1 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | +0.1 % | 30.6 ms | +0.1 % | 41.9 MiB | +0.0 % | 94.7 MiB | -1.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.2 % | 5.14 ms | +0.5 % | 6.8 MiB | +0.0 % | 77.3 MiB | -0.7 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.18 ms | +0.2 % | 30.8 ms | +0.3 % | 30.8 MiB | +0.1 % | 130.1 MiB | -1.1 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.28 ms | +0.4 % | 5.38 ms | +0.4 % | 6.0 MiB | -0.0 % | 75.8 MiB | -0.3 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms | +0.1 % | 14.7 ms | +0.6 % | 31.8 MiB | +0.0 % | 88.9 MiB | +1.5 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.59 ms | +0.2 % | 14.9 ms | +0.3 % | 31.9 MiB | +0.0 % | 88.3 MiB | +1.3 % | **0.97** |  |
| FlatScan | columnarDrain | 30 ms | +0.4 % | 324 ms | +0.4 % | 557.7 MiB | +0.1 % | 544.6 MiB | -0.6 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.5 ms | +0.9 % | 339 ms | +0.3 % | 625.1 MiB | +0.0 % | 489.1 MiB | +3.6 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.6 ms | +0.2 % | 371 ms | +1.8 % | 313.0 MiB | +0.1 % | 1.7 GiB | +185.5 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 ms | -0.1 % | 42.3 ms | +0.7 % | 96.7 MiB | +0.0 % | 250.1 MiB | +1.5 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | +0.0 % | 72 ms | -0.1 % | 93.6 MiB | +0.0 % | 253.7 MiB | +1.7 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.1 ms | -2.5 % | 159 ms | -1.8 % | 80.0 MiB | +0.3 % | 288.1 MiB | -2.5 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.3 ms | -1.4 % | 297 ms | -0.4 % | 200.7 MiB | +0.2 % | 333.8 MiB | +0.8 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 2.97 ms |  | 22.7 ms |  | 32.4 MiB |  | 96.7 MiB |  | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 ms |  | 28.3 ms |  | 44.2 MiB |  | 103.5 MiB |  | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.05 ms | -0.5 % | 61.8 ms | +1.1 % | 98.3 MiB | +0.6 % | 120.4 MiB | -7.7 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 16.2 ms | +6.7 % | 57.3 ms | +2.6 % | 120.1 MiB | -0.0 % | 123.5 MiB | -1.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.56 ms | -0.0 % | 26.2 ms | +0.3 % | 30.3 MiB | -0.1 % | 114.7 MiB | +4.8 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.19 ms | +0.1 % | 28.9 ms | -0.6 % | 30.5 MiB | +0.0 % | 104.6 MiB | -2.2 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.2 % | 81.1 ms | +0.5 % | 82.5 MiB | -0.2 % | 107.0 MiB | -13.3 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 ms | +0.2 % | 70.3 ms | +0.8 % | 82.9 MiB | +0.1 % | 128.3 MiB | +1.3 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | +0.1 % | 203 ms | +0.1 % | 270.1 MiB | +0.0 % | 389.4 MiB | -7.1 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.0 % | 221 ms | +0.0 % | 83.0 MiB | +0.1 % | 224.5 MiB | -2.8 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 497 ms | -0.8 % | 5,692 ms | -0.4 % | 6.3 GiB | -0.0 % | 352.0 MiB | +0.1 % | 0.58 |  |
| NestedScan | hardwoodRowReaderGeneric | 98.9 ms | -3.5 % | 251 ms | -1.6 % | 315.3 MiB | -0.0 % | 401.0 MiB | -4.3 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 102 ms | -4.4 % | 248 ms | -2.4 % | 262.2 MiB | +0.1 % | 351.2 MiB | +0.8 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms |  | 101 ms |  | 130.5 MiB |  | 109.6 MiB |  | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms |  | 79.4 ms |  | 126.2 MiB |  | 147.6 MiB |  | **0.91** |  |
| OneBrc | hardwoodColumnIds | 273 ms | +0.0 % | 650 ms | +0.1 % | 1.1 GiB | +0.0 % | 153.4 MiB | +0.7 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | +0.0 % | 1,183 ms | -0.1 % | 1.2 GiB | +0.0 % | 882.4 MiB | +18.9 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.1 % | 27.5 ms | -8.3 % | 21.6 MiB | +0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.8 ms | -0.3 % | 21.7 ms | -7.1 % | 7.1 MiB | -0.0 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 182 ms | +0.1 % | 253 ms | +2.7 % | 475.6 MiB | -0.1 % | 218.3 MiB | +6.9 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.7 % | 62.2 ms | +0.0 % | 105.9 MiB | -0.0 % | 135.1 MiB | -0.3 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 ms | -1.3 % | 213 ms | +0.5 % | 340.3 MiB | +0.0 % | 371.5 MiB | -4.7 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | -0.3 % | 76 ms | +5.6 % | 39.7 MiB | +0.1 % | 82.8 MiB | +1.5 % | 0.02 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.0 % | 21.6 ms | -0.2 % | 28.8 MiB | +0.0 % | 95.0 MiB | +3.0 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | +0.0 % | 23.1 ms | +0.6 % | 24.2 MiB | +0.1 % | 96.8 MiB | -1.5 % | **0.84** |  |
| WideScan | hardwoodColumnar | 103 ms | -1.0 % | 211 ms | +0.5 % | 222.0 MiB | -0.0 % | 398.7 MiB | -4.2 % | 0.75 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.6 ms | +0.4 % | 379 ms | -4.9 % | 135.7 MiB | +0.5 % | 443.7 MiB | +8.0 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.2 ms | -1.0 % | 90.6 ms | -0.9 % | 82.5 MiB | -1.8 % | 139.0 MiB | -0.6 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 53.5 ms |  | 113 ms |  | 120.7 MiB |  | 156.4 MiB |  | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** WriteBenchmark.hardwoodColumnar[ZSTD]: alloc_bytes -1.8 % from 1ce84bf4b to 664981619
