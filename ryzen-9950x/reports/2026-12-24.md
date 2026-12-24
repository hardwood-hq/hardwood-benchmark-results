# Nightly 2026-12-24

| | |
|---|---|
| Version | 1.2.0-main495da97-SNAPSHOT |
| Commit | [495da97b3](https://github.com/hardwood-hq/hardwood/commit/495da97b3ec46b7a19b8db2aadba663712e4fb43) |
| Run | 2026-12-24T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 52 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.5 ms | -0.3 % | 359 ms | +1.9 % | 388.7 MiB | +0.0 % | 176.0 MiB | -6.1 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 220 ms | -1.3 % | 574 ms | +0.7 % | 786.2 MiB | +0.0 % | 283.9 MiB | +1.2 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.098 ms | +0.4 % | 0.165 ms | +0.1 % | 39.9 KiB | +1.3 % | 71.5 MiB | -0.7 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.26 ms | +2.3 % | 14.8 ms | +2.0 % | 14.0 MiB | +1.4 % | 91.7 MiB | +4.6 % | 0.55 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +0.1 % | 37.9 ms | +0.5 % | 38.0 MiB | -0.1 % | 114.5 MiB | +1.7 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.3 % | 30.6 ms | +0.3 % | 41.9 MiB | +0.0 % | 95.6 MiB | +0.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.6 % | 5.06 ms | -1.4 % | 6.0 MiB | -11.7 % | 78.6 MiB | +1.0 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.18 ms | +0.1 % | 30.8 ms | +0.3 % | 30.8 MiB | -0.0 % | 127.1 MiB | -0.4 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.26 ms | -1.5 % | 5.29 ms | -1.7 % | 6.0 MiB | -0.2 % | 75.6 MiB | -0.5 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | +0.3 % | 14.7 ms | +0.9 % | 31.8 MiB | +0.0 % | 87.3 MiB | -0.7 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.63 ms | +1.2 % | 15.1 ms | +1.4 % | 31.9 MiB | +0.0 % | 89.7 MiB | +1.7 % | **0.96** |  |
| FlatScan | columnarDrain | 30 ms | +0.2 % | 322 ms | +0.0 % | 557.4 MiB | -0.0 % | 538.7 MiB | -1.1 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.2 ms | -0.3 % | 338 ms | -0.2 % | 625.0 MiB | -0.0 % | 489.4 MiB | +3.6 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.5 ms | -0.0 % | 360 ms | -1.6 % | 313.1 MiB | +0.1 % | 653.2 MiB | +6.8 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7 ms | -0.7 % | 41.6 ms | -0.8 % | 96.7 MiB | +0.0 % | 242.7 MiB | -1.6 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | -0.1 % | 72 ms | +0.0 % | 93.6 MiB | +0.0 % | 252.4 MiB | +0.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 ms | -0.2 % | 159 ms | -0.3 % | 79.9 MiB | +0.1 % | 293.5 MiB | +1.2 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.5 ms | -4.8 % | 275 ms | -5.4 % | 198.7 MiB | -0.8 % | 337.2 MiB | +1.5 % | 0.72 |  |
| MixedRead | hardwoodColumnIdCity | 2.97 ms | +0.1 % | 22.7 ms | -0.4 % | 32.4 MiB | -0.0 % | 97.6 MiB | +0.7 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.13 ms | -6.1 % | 28.2 ms | -0.3 % | 40.0 MiB | -9.5 % | 108.2 MiB | +5.1 % | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 6.11 ms | +0.5 % | 62.3 ms | +1.5 % | 97.9 MiB | +0.2 % | 119.5 MiB | -3.8 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15 ms | -1.2 % | 56.7 ms | +0.8 % | 111.9 MiB | -6.9 % | 135.1 MiB | +8.4 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 8.6 ms | +0.4 % | 26.6 ms | +1.5 % | 30.3 MiB | +0.1 % | 105.6 MiB | -3.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.26 ms | +0.9 % | 29.4 ms | +1.2 % | 30.5 MiB | +0.1 % | 106.1 MiB | -0.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | +0.1 % | 81.5 ms | +0.9 % | 82.2 MiB | -0.5 % | 111.6 MiB | -8.8 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29.1 ms | +0.8 % | 70.9 ms | +0.8 % | 82.8 MiB | -0.0 % | 133.8 MiB | +3.1 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.1 % | 202 ms | -0.3 % | 269.9 MiB | -0.0 % | 400.8 MiB | -5.1 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.2 % | 221 ms | +0.2 % | 82.9 MiB | -0.1 % | 229.6 MiB | -0.6 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 496 ms | -0.6 % | 5,642 ms | -0.9 % | 6.3 GiB | +0.0 % | 354.0 MiB | +0.6 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 97.2 ms | -4.1 % | 248 ms | -2.3 % | 315.3 MiB | +0.0 % | 431.5 MiB | +3.0 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 89.3 ms | -14.8 % | 232 ms | -8.8 % | 262.1 MiB | -0.0 % | 435.5 MiB | +24.0 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.2 % | 103 ms | +1.0 % | 130.5 MiB | +0.0 % | 114.6 MiB | +5.4 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | +0.3 % | 80.1 ms | +0.6 % | 126.2 MiB | +0.0 % | 146.9 MiB | +0.6 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 274 ms | +0.2 % | 647 ms | -0.4 % | 1.1 GiB | +0.0 % | 151.4 MiB | -1.0 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.6 ms | -0.2 % | 1,184 ms | +0.0 % | 1.2 GiB | -0.0 % | 679.3 MiB | -23.0 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.0 % | 32.5 ms | +8.3 % | 21.6 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85.4 ms | +0.6 % | 23.3 ms | +0.0 % | 7.1 MiB | -0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 183 ms | +0.7 % | 252 ms | +2.0 % | 476.4 MiB | +0.0 % | 208.2 MiB | +2.2 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.1 % | 64.4 ms | +3.6 % | 105.8 MiB | -0.0 % | 140.1 MiB | +8.9 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | +0.3 % | 212 ms | +0.5 % | 340.1 MiB | -0.1 % | 374.8 MiB | -1.9 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 213 ms | +0.4 % | 76 ms | +5.6 % | 39.6 MiB | -0.1 % | 83.1 MiB | +0.4 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.3 ms |  | 268 ms |  | 58.5 MiB |  | 178.8 MiB |  | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.0 % | 21.5 ms | -0.9 % | 27.7 MiB | -3.9 % | 97.1 MiB | +4.6 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.72 ms | -0.1 % | 23 ms | -0.1 % | 24.1 MiB | -0.5 % | 100.0 MiB | +3.3 % | **0.84** |  |
| WideScan | hardwoodColumnar | 105 ms | +0.9 % | 211 ms | +0.0 % | 229.6 MiB | +3.3 % | 267.3 MiB | -33.2 % | 0.77 | bimodal |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.1 ms | -0.3 % | 376 ms | -4.4 % | 135.7 MiB | +0.5 % | 446.8 MiB | +8.8 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.1 ms | -1.4 % | 90 ms | -1.5 % | 82.5 MiB | -1.8 % | 138.7 MiB | -0.8 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 53.6 ms | -0.0 % | 113 ms | -0.2 % | 120.7 MiB | -0.0 % | 181.2 MiB | +15.4 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodColumnIdCityFiltered: alloc_bytes -9.5 % from db44d4fd0 to 495da97b3
- **improvement** NestedScanBenchmark.hardwoodRowReaderGeneric: wall_ms -4.2 % from 1ce84bf4b to 664981619
- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: cpu_ms -4.8 % from 1ce84bf4b to 664981619
