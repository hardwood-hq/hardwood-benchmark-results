# Nightly 2026-12-25

| | |
|---|---|
| Version | 1.2.0-mained34e98-SNAPSHOT |
| Commit | [ed34e989f](https://github.com/hardwood-hq/hardwood/commit/ed34e989f9e34b8949acd7b8aab6110e0337276b) |
| Run | 2026-12-25T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 52 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.7 ms | +0.2 % | 360 ms | +2.3 % | 388.5 MiB | -0.1 % | 188.6 MiB | +6.1 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 220 ms | -1.1 % | 572 ms | +0.4 % | 786.5 MiB | +0.1 % | 282.5 MiB | -0.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0977 ms | +0.1 % | 0.166 ms | +0.3 % | 39.9 KiB | +1.3 % | 71.8 MiB | -0.1 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.21 ms | -0.3 % | 14.4 ms | -2.4 % | 13.7 MiB | -0.7 % | 92.6 MiB | +5.7 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.7 ms | -2.5 % | 37.7 ms | +0.1 % | 38.0 MiB | +0.0 % | 112.4 MiB | -0.8 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.3 % | 30.6 ms | +0.2 % | 41.9 MiB | -0.0 % | 98.6 MiB | +4.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.1 % | 5.05 ms | -1.2 % | 6.0 MiB | -11.8 % | 77.4 MiB | -0.7 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.1 % | 31 ms | +0.8 % | 30.8 MiB | -0.0 % | 119.1 MiB | -6.3 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.26 ms | -1.2 % | 5.33 ms | -0.1 % | 6.0 MiB | -0.6 % | 76.1 MiB | +0.3 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.87 ms | +0.6 % | 15 ms | +2.6 % | 31.8 MiB | +0.0 % | 89.3 MiB | +1.7 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.63 ms | +1.1 % | 15.1 ms | +1.4 % | 31.9 MiB | +0.0 % | 91.8 MiB | +4.0 % | **0.96** |  |
| FlatScan | columnarDrain | 30 ms | +0.1 % | 323 ms | +0.3 % | 557.4 MiB | +0.0 % | 547.8 MiB | +0.6 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.4 ms | +0.2 % | 339 ms | +0.3 % | 625.3 MiB | +0.0 % | 479.0 MiB | +0.8 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.6 ms | +0.1 % | 368 ms | +0.5 % | 313.6 MiB | +0.2 % | 687.8 MiB | +5.3 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 ms | -0.3 % | 41.7 ms | -0.7 % | 96.7 MiB | -0.0 % | 242.9 MiB | -1.0 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | +0.2 % | 72.4 ms | +0.5 % | 93.6 MiB | +0.0 % | 247.0 MiB | -2.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16 ms | -2.4 % | 163 ms | +2.5 % | 79.9 MiB | +0.1 % | 290.6 MiB | -1.0 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.2 ms | -4.5 % | 279 ms | -3.6 % | 198.8 MiB | -0.8 % | 347.6 MiB | +4.1 % | 0.72 |  |
| MixedRead | hardwoodColumnIdCity | 2.99 ms | +0.8 % | 22.9 ms | +0.8 % | 32.4 MiB | -0.0 % | 99.5 MiB | +2.4 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.16 ms | -5.2 % | 29.1 ms | +3.1 % | 40.0 MiB | -9.5 % | 133.2 MiB | +28.6 % | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 6.1 ms | -0.0 % | 61.9 ms | +0.6 % | 97.9 MiB | +0.1 % | 136.6 MiB | +12.1 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.6 ms | +3.5 % | 57.5 ms | +1.4 % | 111.8 MiB | -6.9 % | 136.2 MiB | +9.3 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.61 ms | +0.5 % | 26.7 ms | +1.5 % | 30.3 MiB | +0.1 % | 113.7 MiB | +7.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.29 ms | +1.1 % | 29.3 ms | +0.6 % | 30.5 MiB | +0.1 % | 131.0 MiB | +23.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.0 % | 82.6 ms | +1.8 % | 81.9 MiB | -0.8 % | 131.4 MiB | +17.5 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29.1 ms | +1.0 % | 70.9 ms | +0.8 % | 82.4 MiB | -0.5 % | 137.2 MiB | +2.6 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.0 % | 203 ms | +0.1 % | 269.9 MiB | -0.0 % | 441.4 MiB | +5.3 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.5 ms | +0.5 % | 222 ms | +0.2 % | 83.0 MiB | +0.0 % | 241.1 MiB | +5.0 % | **0.85** |  |
| NestedColumnScan | hardwoodColumnReaders | 501 ms | +0.8 % | 5,704 ms | +0.2 % | 6.3 GiB | +0.1 % | 367.8 MiB | +4.5 % | 0.63 |  |
| NestedScan | hardwoodRowReaderGeneric | 98.8 ms | -0.1 % | 253 ms | +0.7 % | 315.3 MiB | -0.0 % | 407.3 MiB | -2.8 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 91.7 ms | -9.7 % | 233 ms | -6.2 % | 262.0 MiB | -0.1 % | 370.9 MiB | -13.8 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.0 % | 104 ms | +0.7 % | 130.4 MiB | -0.0 % | 118.1 MiB | +7.8 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | +0.0 % | 80.5 ms | +0.8 % | 126.2 MiB | -0.0 % | 148.5 MiB | +1.1 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 274 ms | +0.2 % | 650 ms | +0.0 % | 1.1 GiB | -0.0 % | 152.6 MiB | -0.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.0 % | 1,185 ms | +0.1 % | 1.2 GiB | +0.0 % | 1017.5 MiB | +37.1 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms |  | 27.5 ms |  | 21.5 MiB |  |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 81.7 ms |  | 22.3 ms |  | 7.1 MiB |  |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 163 ms |  | 240 ms |  | 475.2 MiB |  | 214.5 MiB |  | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 112 ms |  | 66.7 ms |  | 105.9 MiB |  | 131.1 MiB |  | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms |  | 199 ms |  | 340.0 MiB |  | 360.1 MiB |  | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms |  | 72 ms |  | 39.7 MiB |  | 82.6 MiB |  | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.5 ms | +0.9 % | 271 ms | +1.1 % | 57.8 MiB | -1.2 % | 179.3 MiB | +0.3 % | 0.19 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.2 % | 21.5 ms | -0.9 % | 27.7 MiB | -3.8 % | 98.8 MiB | +4.9 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 ms | +0.2 % | 23 ms | +0.0 % | 24.2 MiB | +0.1 % | 97.0 MiB | -1.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 105 ms | +1.1 % | 211 ms | +0.0 % | 229.7 MiB | +3.4 % | 304.1 MiB | -24.0 % | 0.76 | bimodal |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.3 ms | -0.0 % | 376 ms | -0.7 % | 135.8 MiB | +0.1 % | 419.1 MiB | +2.1 % | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 20.3 ms | +0.2 % | 90.6 ms | +0.0 % | 82.5 MiB | +0.0 % | 140.5 MiB | +0.5 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 54.2 ms | +1.1 % | 113 ms | +0.5 % | 120.7 MiB | +0.0 % | 165.3 MiB | +4.9 % | **0.84** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodDefault[selective]: alloc_bytes -11.8 % from db44d4fd0 to 495da97b3
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: wall_ms -4.7 % from db44d4fd0 to 495da97b3
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: cpu_ms -5.4 % from 664981619 to db44d4fd0
- **improvement** TimeWindowBenchmark.hardwoodColumnFiltered[last25pct]: alloc_bytes -3.9 % from db44d4fd0 to 495da97b3
