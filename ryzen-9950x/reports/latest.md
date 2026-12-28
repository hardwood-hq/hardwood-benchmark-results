# Nightly 2026-12-28

| | |
|---|---|
| Version | 1.2.0-main2f9b5a5-SNAPSHOT |
| Commit | [2f9b5a58e](https://github.com/hardwood-hq/hardwood/commit/2f9b5a58e23d4e474bc152e5021cfe641426a9d6) |
| Run | 2026-12-28T03:00:14+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 52 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.5 ms | -0.4 % | 359 ms | -0.1 % | 389.0 MiB | +0.1 % | 179.1 MiB | -4.5 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 220 ms | -0.4 % | 572 ms | -0.3 % | 786.4 MiB | +0.1 % | 289.1 MiB | +2.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0985 ms | +0.8 % | 0.166 ms | +0.7 % | 39.7 KiB | -0.3 % | 72.2 MiB | +0.6 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.2 ms | -0.5 % | 14.6 ms | +0.1 % | 13.7 MiB | -1.2 % | 90.7 MiB | +2.6 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.4 ms | -2.5 % | 37.2 ms | -1.3 % | 38.0 MiB | -0.1 % | 114.3 MiB | +1.2 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.2 % | 30.6 ms | -0.2 % | 41.9 MiB | +0.0 % | 92.8 MiB | -4.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | +0.3 % | 5.07 ms | +0.3 % | 6.0 MiB | +0.1 % | 78.6 MiB | +0.8 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.2 ms | +0.2 % | 30.7 ms | -0.2 % | 30.8 MiB | +0.0 % | 139.1 MiB | +17.9 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | +0.3 % | 5.28 ms | -0.2 % | 6.0 MiB | +0.0 % | 75.7 MiB | -0.5 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.87 ms | -0.0 % | 14.8 ms | -0.5 % | 31.8 MiB | +0.0 % | 90.0 MiB | +1.0 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.58 ms | -1.1 % | 15.2 ms | -0.1 % | 31.9 MiB | +0.0 % | 87.2 MiB | -2.7 % | **0.96** |  |
| FlatScan | columnarDrain | 30.2 ms | +0.9 % | 325 ms | +0.5 % | 557.9 MiB | +0.0 % | 520.9 MiB | -3.3 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.6 ms | +0.2 % | 344 ms | +1.2 % | 624.9 MiB | -0.0 % | 460.9 MiB | -3.8 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 84.7 ms | -1.0 % | 364 ms | -0.7 % | 312.6 MiB | -0.2 % | 995.1 MiB | +52.3 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 ms | -0.1 % | 41.6 ms | -0.3 % | 96.7 MiB | +0.0 % | 241.8 MiB | -0.4 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 ms | +0.3 % | 72.3 ms | +0.2 % | 93.6 MiB | +0.0 % | 252.7 MiB | +1.6 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17 ms | +3.6 % | 154 ms | -3.4 % | 80.0 MiB | +0.2 % | 288.4 MiB | -0.8 % | **0.89** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28 ms | -0.7 % | 269 ms | -2.0 % | 197.8 MiB | -0.5 % | 360.7 MiB | +3.8 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 3 ms | +0.2 % | 22.3 ms | -1.9 % | 32.4 MiB | +0.0 % | 103.5 MiB | +6.5 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.17 ms | +0.1 % | 28.9 ms | +0.3 % | 40.0 MiB | -0.1 % | 111.3 MiB | -11.2 % | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 6.15 ms | +0.7 % | 62.3 ms | +0.6 % | 98.2 MiB | +0.3 % | 126.0 MiB | -1.6 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 ms | -1.6 % | 56.6 ms | -0.3 % | 111.9 MiB | -6.9 % | 133.1 MiB | +6.5 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 8.59 ms | +0.3 % | 26.6 ms | +0.0 % | 30.4 MiB | +0.1 % | 107.4 MiB | +1.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.15 ms | -0.1 % | 29.3 ms | +0.0 % | 30.5 MiB | +0.1 % | 105.2 MiB | -0.8 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | +0.7 % | 82.2 ms | +0.0 % | 82.1 MiB | -0.2 % | 106.4 MiB | -4.9 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 ms | +0.4 % | 70.9 ms | -0.0 % | 82.4 MiB | -0.4 % | 129.6 MiB | -3.7 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.2 ms | +1.3 % | 205 ms | +1.0 % | 269.9 MiB | -0.1 % | 404.2 MiB | -4.3 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | -0.0 % | 222 ms | +0.4 % | 82.8 MiB | -0.3 % | 232.1 MiB | +0.9 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 502 ms | +0.2 % | 5,780 ms | +1.3 % | 6.3 GiB | +0.0 % | 361.6 MiB | +1.6 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 98.6 ms | +0.1 % | 250 ms | +0.0 % | 315.3 MiB | +0.1 % | 407.7 MiB | -2.2 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 89 ms | -2.9 % | 232 ms | -0.5 % | 262.1 MiB | -0.0 % | 420.8 MiB | +1.8 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | -0.0 % | 103 ms | +0.2 % | 130.5 MiB | +0.0 % | 106.6 MiB | -3.4 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | +0.2 % | 80.6 ms | +0.6 % | 126.2 MiB | +0.0 % | 144.9 MiB | -0.1 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | +0.0 % | 652 ms | +0.3 % | 1.1 GiB | -0.0 % | 151.1 MiB | -0.3 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.1 % | 1,186 ms | +0.1 % | 1.2 GiB | -0.0 % | 623.5 MiB | -3.5 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | +0.1 % | 30 ms | +9.1 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82 ms | +0.1 % | 22.3 ms | +0.0 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 164 ms | +0.5 % | 246 ms | +1.8 % | 475.0 MiB | -0.0 % | 217.0 MiB | +1.2 % | 0.17 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | +0.3 % | 66.7 ms | +0.0 % | 106.0 MiB | +0.1 % | 137.6 MiB | +4.6 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 116 ms | +0.7 % | 204 ms | +3.4 % | 340.1 MiB | +0.0 % | 425.2 MiB | +11.0 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms | +0.0 % | 90 ms | +25.0 % | 39.8 MiB | +0.3 % | 82.2 MiB | -0.9 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.6 ms | +0.6 % | 270 ms | -0.0 % | 58.7 MiB | +0.5 % | 184.3 MiB | +0.7 % | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 ms | +0.1 % | 21.5 ms | +0.0 % | 27.7 MiB | -0.1 % | 100.7 MiB | +2.2 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | -0.1 % | 23.1 ms | +0.3 % | 24.1 MiB | -0.1 % | 102.0 MiB | +5.1 % | **0.84** |  |
| WideScan | hardwoodColumnar | 107 ms | +2.2 % | 219 ms | +1.4 % | 225.8 MiB | +1.1 % | 328.1 MiB | -5.9 % | 0.77 | bimodal |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.5 ms | +0.2 % | 379 ms | +0.7 % | 136.4 MiB | +0.5 % | 364.9 MiB | -12.9 % | 0.63 |  |
| Write | hardwoodColumnar[ZSTD] | 20.3 ms | +0.3 % | 90.2 ms | +0.2 % | 82.3 MiB | -0.2 % | 139.2 MiB | -0.8 % | 0.78 |  |
| Write | hardwoodRow[ZSTD] | 49.7 ms | -7.3 % | 108 ms | -4.0 % | 120.7 MiB | +0.0 % | 184.0 MiB | +11.3 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
