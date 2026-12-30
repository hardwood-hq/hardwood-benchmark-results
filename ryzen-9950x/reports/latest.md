# Nightly 2026-12-30

| | |
|---|---|
| Version | 1.2.0-main0ad7de0-SNAPSHOT |
| Commit | [0ad7de0c6](https://github.com/hardwood-hq/hardwood/commit/0ad7de0c65203c443c4cc334d83c983244b5ab9f) |
| Run | 2026-12-30T03:00:14+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.5 ms | -0.4 % | 358 ms | -0.3 % | 388.7 MiB | -0.0 % | 175.1 MiB | -2.7 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | +0.4 % | 574 ms | +0.3 % | 786.1 MiB | -0.0 % | 290.4 MiB | +2.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0975 ms | -0.8 % | 0.165 ms | -0.3 % | 39.4 KiB | -1.1 % | 71.9 MiB | +0.0 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.18 ms | -1.1 % | 14.2 ms | -2.2 % | 13.5 MiB | -1.3 % | 89.0 MiB | -1.9 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +2.9 % | 37.9 ms | +0.5 % | 38.0 MiB | -0.1 % | 115.7 MiB | +1.3 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.2 % | 30.8 ms | +0.5 % | 41.9 MiB | -0.0 % | 92.0 MiB | -4.6 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.05 ms | +1.8 % | 5.13 ms | +1.5 % | 6.1 MiB | +1.6 % | 77.2 MiB | -0.6 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.19 ms | -0.2 % | 30.7 ms | -0.3 % | 30.8 MiB | -0.1 % | 117.5 MiB | -0.3 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | +0.4 % | 5.34 ms | +0.3 % | 6.0 MiB | +0.5 % | 75.3 MiB | -1.2 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | -0.6 % | 14.9 ms | -0.1 % | 31.8 MiB | -0.0 % | 87.6 MiB | -1.9 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.57 ms | -0.6 % | 15.3 ms | +0.4 % | 31.9 MiB | -0.0 % | 84.2 MiB | -1.2 % | **0.96** |  |
| FlatScan | columnarDrain | 30 ms | -0.4 % | 324 ms | -0.5 % | 557.9 MiB | -0.0 % | 535.5 MiB | +1.9 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.4 ms | -0.1 % | 343 ms | -0.2 % | 624.8 MiB | -0.1 % | 475.2 MiB | +2.9 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.3 ms | +0.4 % | 376 ms | +3.0 % | 312.8 MiB | -0.0 % | 2.0 GiB | +238.2 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.09 ms | +0.4 % | 42.3 ms | +0.2 % | 96.7 MiB | +0.0 % | 246.8 MiB | +1.6 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | -0.2 % | 72.1 ms | -0.1 % | 93.6 MiB | -0.0 % | 246.2 MiB | -1.0 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17 ms | +0.1 % | 153 ms | -0.3 % | 80.0 MiB | -0.0 % | 308.7 MiB | +6.2 % | **0.89** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 27.9 ms | -0.5 % | 269 ms | -0.4 % | 197.8 MiB | -0.1 % | 364.0 MiB | +2.2 % | 0.76 |  |
| HardwoodBuild | verify | 36.1 s |  | 352.0 s |  |  |  |  |  |  |  |
| MixedRead | hardwoodColumnIdCity | 3 ms | -0.0 % | 22.4 ms | -0.2 % | 32.4 MiB | +0.0 % | 98.2 MiB | -1.4 % | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.13 ms | -0.8 % | 28.6 ms | -1.7 % | 40.0 MiB | -0.0 % | 112.4 MiB | -10.3 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.09 ms | -0.9 % | 63.1 ms | +1.7 % | 98.3 MiB | +0.5 % | 126.2 MiB | -1.4 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.7 ms | +4.9 % | 58.1 ms | +2.5 % | 111.9 MiB | +0.0 % | 138.0 MiB | +2.1 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.93 ms | +4.0 % | 27.1 ms | +2.0 % | 30.4 MiB | +0.1 % | 114.9 MiB | +7.0 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.18 ms | +0.2 % | 29.3 ms | +0.0 % | 30.5 MiB | +0.1 % | 111.9 MiB | +6.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.7 ms | -0.1 % | 82.2 ms | +0.0 % | 82.2 MiB | +0.1 % | 143.0 MiB | +28.7 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | -0.3 % | 71.1 ms | +0.4 % | 82.3 MiB | -0.1 % | 136.9 MiB | +5.7 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.1 ms | -0.2 % | 203 ms | -0.4 % | 270.0 MiB | +0.0 % | 402.6 MiB | -8.8 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | -0.1 % | 222 ms | +0.2 % | 82.9 MiB | -0.1 % | 224.9 MiB | -2.2 % | **0.85** |  |
| NestedColumnScan | hardwoodColumnReaders | 489 ms | -2.4 % | 5,550 ms | -3.3 % | 6.2 GiB | -0.7 % | 327.9 MiB | -9.3 % | 0.54 |  |
| NestedScan | hardwoodRowReaderGeneric | 98 ms | -0.6 % | 244 ms | -2.5 % | 297.3 MiB | -5.7 % | 309.1 MiB | -25.3 % | **0.98** | bimodal |
| NestedScan | hardwoodRowReaderTyped | 89.4 ms | -2.5 % | 232 ms | -0.1 % | 244.0 MiB | -6.9 % | 396.0 MiB | -0.3 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.5 % | 103 ms | -0.2 % | 130.5 MiB | +0.0 % | 112.5 MiB | +3.1 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12 ms | -0.7 % | 80.1 ms | -0.5 % | 126.3 MiB | +0.0 % | 145.2 MiB | +0.2 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 278 ms | +1.6 % | 653 ms | +0.3 % | 1.1 GiB | +0.0 % | 157.3 MiB | +3.0 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.2 % | 1,191 ms | +0.4 % | 1.2 GiB | +0.0 % | 1.3 GiB | +111.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | -0.0 % | 30 ms | +0.0 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82.2 ms | +0.3 % | 20.8 ms | -6.9 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 164 ms | +0.1 % | 266 ms | +8.1 % | 475.8 MiB | +0.1 % | 218.4 MiB | +1.8 % | 0.17 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | +0.1 % | 60 ms | -10.0 % | 106.0 MiB | +0.0 % | 131.1 MiB | -1.1 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms | -0.3 % | 198 ms | -0.6 % | 340.1 MiB | +0.0 % | 367.5 MiB | -5.4 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 204 ms | -0.3 % | 94 ms | +30.6 % | 39.7 MiB | -0.1 % | 80.5 MiB | -2.9 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.3 ms | -1.0 % | 269 ms | -0.6 % | 58.4 MiB | -0.1 % | 176.8 MiB | -4.1 % | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.25 ms | +0.4 % | 21.6 ms | +0.3 % | 27.6 MiB | -0.1 % | 98.2 MiB | -1.3 % | 0.69 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 ms | +0.1 % | 23 ms | -0.2 % | 24.2 MiB | +0.1 % | 98.7 MiB | +1.7 % | **0.84** |  |
| WideScan | hardwoodColumnar | 106 ms | +0.9 % | 218 ms | +0.5 % | 228.5 MiB | +1.8 % | 312.7 MiB | -10.3 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.8 ms | -1.1 % | 376 ms | +0.0 % | 136.5 MiB | +0.0 % | 434.1 MiB | +3.6 % | 0.64 |  |
| Write | hardwoodColumnar[ZSTD] | 20.2 ms | -0.5 % | 89.6 ms | -0.7 % | 82.4 MiB | +0.1 % | 140.9 MiB | +0.3 % | 0.78 |  |
| Write | hardwoodRow[ZSTD] | 49.4 ms | -0.7 % | 108 ms | -0.4 % | 120.7 MiB | +0.0 % | 161.4 MiB | -5.6 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: wall_ms +3.3 % from ed34e989f to 8963629ad; side by side wall_ms +3.9 %
