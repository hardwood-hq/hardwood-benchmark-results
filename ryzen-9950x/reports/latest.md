# Nightly 2026-12-17

| | |
|---|---|
| Version | 1.1.0-main08343e2-SNAPSHOT |
| Commit | [08343e2a0](https://github.com/hardwood-hq/hardwood/commit/08343e2a0e14c28706ecf00dfeed60b25a9a9cbe) |
| Run | 2026-12-17T03:00:24+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 48 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | +0.1 % | 354 ms | -1.0 % | 388.9 MiB | +0.1 % | 192.8 MiB | +4.5 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 224 ms | +1.2 % | 566 ms | -1.0 % | 785.8 MiB | +0.0 % | 279.7 MiB | -3.9 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0973 ms | -0.8 % | 0.164 ms | -0.5 % | 39.3 KiB | -0.6 % | 72.0 MiB | +0.5 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.18 ms | -6.9 % | 14.4 ms | -4.5 % | 13.7 MiB | -5.2 % | 91.0 MiB | -0.5 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.6 ms | -2.5 % | 37.4 ms | -1.3 % | 38.0 MiB | -0.0 % | 114.5 MiB | -0.7 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.85 ms | -0.3 % | 30.5 ms | -0.1 % | 41.9 MiB | -0.0 % | 97.0 MiB | +0.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.3 % | 5.1 ms | +0.1 % | 6.8 MiB | +0.2 % | 78.1 MiB | +0.8 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | +0.0 % | 30.6 ms | -0.3 % | 30.8 MiB | -0.0 % | 131.6 MiB | +9.5 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | -3.5 % | 5.36 ms | +0.2 % | 6.0 MiB | -1.2 % | 76.0 MiB | -0.0 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms | -0.3 % | 14.7 ms | +0.5 % | 31.8 MiB | -0.0 % | 88.9 MiB | +1.0 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.59 ms | -0.2 % | 15 ms | +0.3 % | 31.9 MiB | -0.0 % | 84.0 MiB | -7.3 % | **0.96** |  |
| FlatScan | columnarDrain | 30.4 ms | -2.8 % | 325 ms | +0.3 % | 557.9 MiB | -0.0 % | 548.9 MiB | +2.2 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.1 ms | -7.5 % | 337 ms | +0.0 % | 624.0 MiB | +0.0 % | 442.8 MiB | +1.0 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.3 ms | -2.4 % | 361 ms | -0.9 % | 312.2 MiB | -0.0 % | 627.7 MiB | +4.5 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.09 ms | +0.2 % | 42.3 ms | -0.1 % | 96.7 MiB | +0.0 % | 246.5 MiB | +2.9 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | +0.2 % | 72 ms | +0.0 % | 93.6 MiB | +0.0 % | 249.5 MiB | -1.4 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.5 ms | -1.2 % | 163 ms | +2.3 % | 79.8 MiB | +0.2 % | 295.4 MiB | +1.8 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.7 ms | +0.0 % | 298 ms | +1.4 % | 200.3 MiB | +0.2 % | 337.6 MiB | +4.9 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.02 ms | -0.1 % | 23.2 ms | -1.1 % | 32.4 MiB | +0.0 % | 100.0 MiB | +0.9 % | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 ms | +0.0 % | 27.6 ms | -0.8 % | 44.2 MiB | +0.0 % | 103.1 MiB | +0.5 % | **0.93** |  |
| MixedRead | hardwoodColumnIdTags | 6.07 ms | -1.0 % | 62.5 ms | +1.6 % | 98.5 MiB | +0.8 % | 138.5 MiB | +12.6 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 ms | +2.2 % | 55.9 ms | -0.8 % | 120.1 MiB | -0.2 % | 127.3 MiB | -1.3 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.57 ms | -0.0 % | 26.2 ms | -0.6 % | 30.3 MiB | +0.0 % | 106.8 MiB | +1.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 ms | -0.3 % | 29.1 ms | -0.6 % | 30.5 MiB | -0.1 % | 114.7 MiB | +8.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.6 ms | +0.3 % | 79.3 ms | -1.8 % | 82.5 MiB | -0.3 % | 124.6 MiB | +0.8 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | +0.5 % | 69.4 ms | -1.6 % | 82.8 MiB | -0.2 % | 115.2 MiB | -9.7 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.1 % | 202 ms | +0.0 % | 270.1 MiB | +0.0 % | 413.0 MiB | -2.4 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.0 % | 222 ms | +0.6 % | 82.9 MiB | -0.1 % | 229.0 MiB | -1.6 % | **0.85** |  |
| NestedColumnScan | hardwoodColumnReaders | 522 ms | +0.1 % | 5,612 ms | +0.3 % | 6.2 GiB | -0.0 % | 326.8 MiB | +6.6 % | 0.55 |  |
| NestedScan | hardwoodRowReaderGeneric | 102 ms | -0.1 % | 255 ms | +0.0 % | 315.5 MiB | +0.0 % | 416.5 MiB | +6.7 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 106 ms | -1.1 % | 254 ms | -0.8 % | 262.6 MiB | -0.0 % | 351.8 MiB | -5.1 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.3 % | 107 ms | -0.5 % | 130.5 MiB | -0.0 % | 112.4 MiB | +4.8 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.1 % | 85.1 ms | -1.0 % | 126.3 MiB | +0.0 % | 145.0 MiB | -1.7 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.3 % | 648 ms | +0.1 % | 1.1 GiB | -0.0 % | 150.5 MiB | -2.9 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.2 % | 1,185 ms | -0.0 % | 1.2 GiB | -0.0 % | 653.5 MiB | -16.1 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.1 % | 30 ms | +0.0 % | 21.6 MiB | +0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85 ms | -0.0 % | 24.2 ms | +3.6 % | 7.1 MiB | -0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 182 ms | +1.1 % | 237 ms | -4.1 % | 475.8 MiB | -0.0 % | 207.9 MiB | +5.7 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.3 % | 61.1 ms | -5.2 % | 106.0 MiB | +0.1 % | 136.6 MiB | +3.8 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | -0.1 % | 212 ms | +0.5 % | 340.3 MiB | +0.0 % | 393.6 MiB | -0.5 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | -0.3 % | 84 ms | +5.0 % | 39.6 MiB | +0.1 % | 81.4 MiB | +0.0 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 ms | -0.9 % | 21.7 ms | -0.4 % | 28.8 MiB | +0.0 % | 87.7 MiB | -5.4 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | +0.8 % | 23 ms | -1.0 % | 24.2 MiB | +0.3 % | 99.4 MiB | -1.1 % | **0.84** |  |
| WideScan | hardwoodColumnar | 102 ms | -1.5 % | 210 ms | -2.3 % | 221.9 MiB | -0.6 % | 346.0 MiB | -13.7 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.9 ms | -1.1 % | 402 ms | -0.6 % | 135.0 MiB | +0.0 % | 387.0 MiB | -9.8 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms | -0.2 % | 94.1 ms | +0.9 % | 84.0 MiB | -0.0 % | 142.2 MiB | +0.8 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.5 ms | -0.3 % | 122 ms | -0.9 % | 122.3 MiB | +0.0 % | 158.8 MiB | -12.1 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
