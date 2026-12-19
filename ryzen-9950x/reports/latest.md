# Nightly 2026-12-19

| | |
|---|---|
| Version | 1.1.0-main271778e-SNAPSHOT |
| Commit | [271778eef](https://github.com/hardwood-hq/hardwood/commit/271778eefef5dbe0777d205f3cadecbbba4e3080) |
| Run | 2026-12-19T03:00:16+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 50 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.8 ms | +0.4 % | 353 ms | -0.3 % | 388.8 MiB | +0.0 % | 201.9 MiB | +4.7 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 224 ms | +0.9 % | 570 ms | +0.4 % | 786.4 MiB | +0.1 % | 280.1 MiB | +0.2 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0981 ms | +0.8 % | 0.164 ms | -0.1 % | 39.4 KiB | +0.1 % | 72.0 MiB | +0.5 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.2 ms | -0.3 % | 14.4 ms | -1.4 % | 13.7 MiB | -0.1 % | 91.1 MiB | +0.1 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 11.1 ms | +2.0 % | 38.1 ms | +0.8 % | 38.0 MiB | -0.0 % | 111.9 MiB | -3.0 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.1 % | 30.6 ms | -0.0 % | 41.9 MiB | -0.0 % | 96.4 MiB | -0.3 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | +0.1 % | 5.14 ms | +0.8 % | 6.8 MiB | +0.7 % | 77.4 MiB | -0.5 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.17 ms | +0.0 % | 30.7 ms | +0.0 % | 30.8 MiB | -0.0 % | 127.6 MiB | -3.0 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.29 ms | -1.7 % | 5.39 ms | +0.7 % | 6.0 MiB | -0.6 % | 76.1 MiB | +0.1 % | 0.50 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms | +0.2 % | 14.7 ms | +0.3 % | 31.8 MiB | +0.0 % | 87.6 MiB | -0.6 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.58 ms | -0.3 % | 15 ms | +0.6 % | 31.9 MiB | +0.0 % | 84.4 MiB | -4.5 % | **0.97** |  |
| FlatScan | columnarDrain | 29.9 ms | -1.7 % | 323 ms | -0.4 % | 557.3 MiB | -0.1 % | 540.5 MiB | -1.3 % | 0.33 |  |
| FlatScan | hardwoodColumnar | 54 ms | -0.2 % | 338 ms | +0.3 % | 625.0 MiB | +0.2 % | 469.6 MiB | +6.1 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.4 ms | -0.1 % | 362 ms | +0.5 % | 312.7 MiB | +0.1 % | 605.1 MiB | -3.4 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.06 ms | -0.3 % | 41.9 ms | -1.0 % | 96.7 MiB | -0.0 % | 246.7 MiB | +2.4 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | +0.0 % | 72.1 ms | +0.1 % | 93.6 MiB | +0.0 % | 248.2 MiB | -0.5 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.6 ms | -0.8 % | 164 ms | +2.9 % | 79.7 MiB | +0.1 % | 290.0 MiB | -0.8 % | **0.83** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 ms | +0.6 % | 291 ms | -2.5 % | 199.8 MiB | -0.2 % | 327.0 MiB | -1.0 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.03 ms | +0.1 % | 23.3 ms | -1.2 % | 32.4 MiB | -0.0 % | 99.9 MiB | +0.8 % | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.5 ms | +0.3 % | 27.6 ms | +0.1 % | 44.2 MiB | -0.0 % | 104.5 MiB | +1.4 % | **0.93** |  |
| MixedRead | hardwoodColumnIdTags | 6.08 ms | -0.3 % | 61.1 ms | -0.7 % | 98.0 MiB | +0.3 % | 130.4 MiB | -5.0 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.3 ms | +3.4 % | 56.2 ms | +0.6 % | 120.2 MiB | -0.1 % | 125.5 MiB | -1.1 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.56 ms | -0.1 % | 26.1 ms | -0.5 % | 30.3 MiB | -0.1 % | 109.4 MiB | +2.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.36 ms | +2.1 % | 29 ms | -0.3 % | 30.5 MiB | +0.2 % | 106.9 MiB | +0.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | +0.5 % | 80.7 ms | +0.0 % | 82.7 MiB | -0.0 % | 147.7 MiB | +18.5 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 ms | +0.2 % | 70.6 ms | +0.4 % | 82.8 MiB | -0.2 % | 129.8 MiB | +12.7 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | +0.1 % | 203 ms | +0.4 % | 269.9 MiB | -0.0 % | 424.1 MiB | +2.7 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.1 % | 220 ms | -0.8 % | 83.1 MiB | +0.3 % | 230.9 MiB | -0.9 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 499 ms | -4.3 % | 5,712 ms | +1.8 % | 6.3 GiB | +0.3 % | 364.7 MiB | +12.2 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 104 ms | +1.5 % | 256 ms | +0.4 % | 315.1 MiB | -0.1 % | 418.8 MiB | +0.5 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 106 ms | +0.0 % | 254 ms | +0.0 % | 262.0 MiB | -0.2 % | 344.1 MiB | -4.5 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.5 % | 102 ms | -4.6 % | 130.5 MiB | -0.0 % | 104.7 MiB | -5.7 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +0.6 % | 80.7 ms | -5.6 % | 126.2 MiB | -0.0 % | 146.8 MiB | +0.1 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 274 ms | +0.1 % | 650 ms | +0.3 % | 1.1 GiB | -0.0 % | 152.3 MiB | -1.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.0 % | 1,184 ms | -0.1 % | 1.2 GiB | +0.0 % | 901.3 MiB | +26.8 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.1 % | 30 ms | +0.0 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85.1 ms | +0.1 % | 23.3 ms | +0.0 % | 7.1 MiB | -0.0 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 183 ms | +0.8 % | 247 ms | +0.7 % | 475.9 MiB | -0.0 % | 203.6 MiB | +3.4 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms | -0.4 % | 65.6 ms | +3.5 % | 105.8 MiB | -0.1 % | 123.6 MiB | -8.2 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 ms | +0.6 % | 211 ms | -0.5 % | 340.1 MiB | -0.1 % | 382.1 MiB | -2.9 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 213 ms | +0.3 % | 72 ms | -10.0 % | 39.6 MiB | -0.3 % | 83.1 MiB | +2.1 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.2 % | 21.6 ms | -0.4 % | 28.8 MiB | -0.0 % | 90.2 MiB | -2.6 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | +0.5 % | 23 ms | +0.1 % | 24.2 MiB | +0.2 % | 95.5 MiB | -5.0 % | **0.84** |  |
| WideScan | hardwoodColumnar | 107 ms | +2.9 % | 215 ms | +1.4 % | 222.1 MiB | -0.5 % | 416.4 MiB | -1.4 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.3 ms |  | 398 ms |  | 135.0 MiB |  | 424.2 MiB |  | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.4 ms |  | 91.4 ms |  | 84.0 MiB |  | 139.4 MiB |  | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55 ms |  | 116 ms |  | 122.1 MiB |  | 183.6 MiB |  | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
