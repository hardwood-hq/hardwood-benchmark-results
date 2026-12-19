# Nightly 2026-12-19

| | |
|---|---|
| Version | 1.1.0-main271778e-SNAPSHOT |
| Commit | [271778eef](https://github.com/hardwood-hq/hardwood/commit/271778eefef5dbe0777d205f3cadecbbba4e3080) |
| Run | 2026-12-19T03:02:11+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 56 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 220 ms | +1.2 % | 1,632 ms | +0.4 % | 369.5 MiB | -0.1 % | 161.9 MiB | +0.2 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 995 ms | -1.0 % | 2,500 ms | +0.2 % | 767.3 MiB | -0.0 % | 296.2 MiB | +2.0 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.399 ms | +0.5 % | 0.622 ms | -0.4 % | 39.3 KiB | -0.1 % | 71.7 MiB | +0.5 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.5 % | 52.2 ms | -0.6 % | 11.5 MiB | -0.5 % | 79.8 MiB | -2.6 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 44.2 ms | +1.9 % | 143 ms | +0.6 % | 33.2 MiB | +0.7 % | 98.0 MiB | -1.2 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.3 ms | -0.3 % | 88.4 ms | +1.4 % | 40.7 MiB | -0.0 % | 82.9 MiB | -4.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.7 ms | +0.6 % | 20.9 ms | +0.4 % | 6.0 MiB | -0.1 % | 74.5 MiB | -1.2 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.2 ms | +1.9 % | 98.5 ms | +1.4 % | 29.6 MiB | +0.0 % | 79.7 MiB | +2.5 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 5.99 ms | -0.7 % | 20.2 ms | +0.9 % | 5.3 MiB | +0.1 % | 75.2 MiB | +1.0 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | +0.1 % | 50.6 ms | +0.5 % | 31.8 MiB | +0.0 % | 75.0 MiB | -0.1 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.7 ms | +0.5 % | 56.7 ms | +1.0 % | 31.9 MiB | -0.0 % | 91.6 MiB | +0.6 % | **0.94** |  |
| FlatScan | columnarDrain | 132 ms | -1.4 % | 868 ms | -1.4 % | 541.3 MiB | +0.0 % | 425.4 MiB | -4.0 % | 0.27 |  |
| FlatScan | hardwoodColumnar | 254 ms | -0.1 % | 1,040 ms | -1.9 % | 608.9 MiB | +0.0 % | 377.5 MiB | -8.2 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 397 ms | -7.3 % | 1,097 ms | -3.5 % | 290.9 MiB | -1.3 % | 887.0 MiB | -44.0 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.8 ms | -1.4 % | 135 ms | -1.3 % | 95.9 MiB | +0.0 % | 187.0 MiB | +2.2 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 ms | +0.1 % | 279 ms | +0.4 % | 99.3 MiB | +0.0 % | 216.2 MiB | -0.5 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.7 ms | -0.8 % | 611 ms | -1.6 % | 74.3 MiB | -0.0 % | 217.5 MiB | -3.7 % | 0.78 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 197 ms | -0.6 % | 1,237 ms | +0.0 % | 170.4 MiB | -0.2 % | 256.0 MiB | +1.1 % | 0.78 |  |
| MixedRead | hardwoodColumnIdCity | 12.8 ms | +0.9 % | 64.4 ms | +0.4 % | 32.4 MiB | -0.0 % | 86.8 MiB | +1.6 % | **0.80** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 ms | -0.4 % | 84.6 ms | +0.0 % | 44.2 MiB | +0.0 % | 98.5 MiB | +1.9 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.6 ms | +0.8 % | 165 ms | +0.1 % | 101.8 MiB | +0.8 % | 112.1 MiB | +3.4 % | 0.72 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.8 ms | +1.5 % | 176 ms | -0.1 % | 120.6 MiB | -0.1 % | 113.7 MiB | -1.6 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +0.1 % | 90.4 ms | -0.5 % | 29.6 MiB | +0.0 % | 102.9 MiB | +1.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | -0.1 % | 94.3 ms | +0.0 % | 29.4 MiB | +0.0 % | 102.1 MiB | +3.3 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 133 ms | -0.4 % | 238 ms | +0.5 % | 83.6 MiB | +0.9 % | 109.0 MiB | +1.9 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 ms | +0.1 % | 203 ms | +1.4 % | 82.6 MiB | -0.3 % | 126.6 MiB | -0.9 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 91.4 ms | -1.4 % | 535 ms | -0.2 % | 268.4 MiB | -0.1 % | 159.6 MiB | -4.2 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | -0.2 % | 575 ms | +0.9 % | 80.5 MiB | -0.1 % | 274.1 MiB | +27.4 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,499 ms | -7.3 % | 18,490 ms | -1.3 % | 6.2 GiB | -0.1 % | 241.5 MiB | +2.9 % | 0.34 |  |
| NestedScan | hardwoodRowReaderGeneric | 392 ms | -0.5 % | 863 ms | -2.6 % | 308.6 MiB | -0.3 % | 783.1 MiB | +4.0 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 416 ms | -1.2 % | 867 ms | -3.7 % | 255.2 MiB | -0.5 % | 1023.1 MiB | +42.9 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 48.8 ms | -6.6 % | 334 ms | -7.4 % | 126.7 MiB | -0.0 % | 86.8 MiB | +0.6 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45.4 ms | +0.5 % | 249 ms | -9.3 % | 123.8 MiB | +0.1 % | 129.2 MiB | +23.7 % | **0.90** | not settled |
| OneBrc | hardwoodColumnIds | 1,305 ms | -0.3 % | 2,512 ms | -0.4 % | 1.1 GiB | -0.0 % | 145.4 MiB | +1.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 490 ms | -0.4 % | 3,564 ms | -0.3 % | 1.1 GiB | -0.0 % | 908.4 MiB | +11.6 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 310 ms | -0.3 % | 138 ms | -8.3 % | 21.7 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 113 ms | +2.1 % | 53.3 ms | +0.0 % | 7.1 MiB | -0.1 % | 74.7 MiB | +1.1 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 465 ms | -2.7 % | 1,067 ms | -1.2 % | 468.0 MiB | -0.1 % | 191.1 MiB | +0.8 % | 0.25 |  |
| S3Scan | hardwoodProjectedScan | 175 ms | -0.2 % | 288 ms | +4.8 % | 105.5 MiB | +0.1 % | 137.6 MiB | +9.1 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 241 ms | -0.9 % | 632 ms | -8.7 % | 315.9 MiB | -0.1 % | 319.2 MiB | -2.6 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 309 ms | +0.1 % | 355 ms | +10.9 % | 39.8 MiB | +0.4 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.1 ms | -0.9 % | 72.6 ms | -0.8 % | 27.6 MiB | -0.0 % | 83.9 MiB | -0.3 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 ms | -0.5 % | 86.8 ms | -0.3 % | 21.9 MiB | -0.0 % | 78.6 MiB | -1.4 % | **0.82** |  |
| WideScan | hardwoodColumnar | 353 ms | +0.3 % | 580 ms | -1.7 % | 223.6 MiB | +0.3 % | 494.1 MiB | -8.2 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 273 ms |  | 1,255 ms |  | 131.3 MiB |  | 404.9 MiB |  | 0.61 |  |
| Write | hardwoodColumnar[ZSTD] | 96.8 ms |  | 401 ms |  | 81.4 MiB |  | 141.2 MiB |  | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 238 ms |  | 522 ms |  | 119.7 MiB |  |  |  | **0.88** | not settled |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **unstable** NullableScanBenchmark.hardwoodColumns[50]: not settled in the last 3 nights (not settled, not settled, not settled), since 08343e2a0
- **improvement** NestedScanBenchmark.hardwoodRowReaderGeneric: wall_ms -10.6 % from 714f4834f to d2473fae0
- **improvement** NullableScanBenchmark.hardwoodColumns[10]: wall_ms -7.5 % from bbed492ec to 271778eef
