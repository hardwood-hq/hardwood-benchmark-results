# Nightly 2026-12-15

| | |
|---|---|
| Version | 1.1.0-main714f483-SNAPSHOT |
| Commit | [714f4834f](https://github.com/hardwood-hq/hardwood/commit/714f4834f485664b29de455d1bf73d60d3c57ea5) |
| Run | 2026-12-15T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 49 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.4 ms | -0.3 % | 356 ms | -0.4 % | 388.7 MiB | +0.0 % | 191.6 MiB | +4.2 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | +0.0 % | 572 ms | +0.0 % | 786.1 MiB | +0.0 % | 285.2 MiB | -0.1 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0967 ms | -1.7 % | 0.164 ms | -0.9 % | 39.3 KiB | -0.9 % | 71.9 MiB | +0.2 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.35 ms | -0.4 % | 15 ms | -0.2 % | 14.4 MiB | +0.1 % | 91.3 MiB | +1.3 % | 0.57 | not settled |
| DictionaryFilter | hardwoodRowLtWide | 10.9 ms | -0.5 % | 38.2 ms | +0.2 % | 38.0 MiB | -0.1 % | 115.6 MiB | +0.7 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.88 ms | +0.2 % | 30.6 ms | +0.0 % | 41.9 MiB | -0.1 % | 97.1 MiB | +1.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.4 % | 5.08 ms | -0.2 % | 6.8 MiB | -0.2 % | 78.0 MiB | +0.7 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.14 ms | -0.3 % | 30.7 ms | -0.3 % | 30.8 MiB | -0.1 % | 118.7 MiB | -0.1 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.32 ms | +0.2 % | 5.39 ms | +0.9 % | 6.1 MiB | +0.2 % | 75.6 MiB | -0.8 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms | -0.3 % | 14.6 ms | -0.5 % | 31.8 MiB | -0.0 % | 87.4 MiB | -0.0 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.61 ms | +0.3 % | 15 ms | +0.2 % | 31.9 MiB | -0.0 % | 87.0 MiB | -1.6 % | **0.96** |  |
| FlatScan | columnarDrain | 31.4 ms | +0.4 % | 326 ms | +0.5 % | 557.9 MiB | -0.0 % | 558.4 MiB | +4.0 % | 0.45 |  |
| FlatScan | hardwoodColumnar | 58.6 ms | -0.4 % | 340 ms | -0.3 % | 623.8 MiB | -0.1 % | 464.1 MiB | +5.8 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 87.8 ms | -0.3 % | 365 ms | +0.0 % | 312.3 MiB | -0.1 % | 610.3 MiB | +1.1 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.02 ms | -0.5 % | 41.4 ms | -4.6 % | 96.7 MiB | -1.4 % | 244.0 MiB | -0.8 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | +0.4 % | 72.1 ms | +0.4 % | 93.6 MiB | -0.1 % | 250.8 MiB | +1.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.9 ms | +2.8 % | 157 ms | -1.9 % | 79.6 MiB | -0.1 % | 287.9 MiB | -3.6 % | **0.83** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.9 ms | +0.3 % | 289 ms | -1.0 % | 199.3 MiB | -0.2 % | 329.8 MiB | -0.4 % | 0.72 |  |
| MixedRead | hardwoodColumnIdCity | 3.02 ms | +0.1 % | 23.2 ms | -1.2 % | 32.4 MiB | -0.0 % | 96.3 MiB | -2.7 % | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 ms | -0.6 % | 27.8 ms | -0.3 % | 44.2 MiB | -0.0 % | 103.2 MiB | +1.2 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.08 ms | -1.4 % | 62.5 ms | +0.8 % | 97.9 MiB | -0.0 % | 120.7 MiB | -0.7 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.3 ms | +3.4 % | 56.8 ms | +0.7 % | 120.2 MiB | -0.1 % | 130.9 MiB | -0.1 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.56 ms | +0.0 % | 26.3 ms | -0.5 % | 30.3 MiB | -0.0 % | 109.0 MiB | +2.3 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.24 ms | +0.5 % | 29.3 ms | -0.2 % | 30.5 MiB | -0.0 % | 105.1 MiB | -2.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.3 % | 80.4 ms | -0.5 % | 82.3 MiB | -0.5 % | 122.4 MiB | -6.3 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.5 ms | -1.4 % | 70.3 ms | -1.0 % | 83.2 MiB | +0.2 % | 111.1 MiB | -17.6 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28 ms | +0.0 % | 202 ms | -0.3 % | 270.0 MiB | +0.0 % | 433.6 MiB | +4.9 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.0 % | 221 ms | +0.0 % | 83.0 MiB | -0.1 % | 235.2 MiB | +0.3 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 520 ms | -0.6 % | 5,640 ms | -0.3 % | 6.2 GiB | +0.1 % | 296.5 MiB | -4.6 % | 0.46 |  |
| NestedScan | hardwoodRowReaderGeneric | 110 ms | -0.8 % | 262 ms | -0.4 % | 315.6 MiB | -5.8 % | 417.4 MiB | +14.5 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 109 ms | -2.8 % | 256 ms | -3.2 % | 262.4 MiB | -6.8 % | 250.9 MiB | -40.4 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.1 % | 108 ms | +0.2 % | 130.5 MiB | -0.1 % | 108.0 MiB | -0.5 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.6 % | 84.6 ms | -1.7 % | 126.2 MiB | -0.1 % | 145.1 MiB | -1.7 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | +0.0 % | 650 ms | +0.1 % | 1.1 GiB | -0.0 % | 148.3 MiB | -4.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.2 % | 1,185 ms | -0.0 % | 1.2 GiB | -0.0 % | 505.4 MiB | -58.0 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.2 % | 30 ms | +0.0 % | 21.6 MiB | -0.2 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.6 ms | -0.5 % | 23.3 ms | +0.0 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 180 ms | -0.7 % | 255 ms | +2.7 % | 476.4 MiB | +0.1 % | 213.6 MiB | +8.6 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.2 % | 64.4 ms | +0.0 % | 106.1 MiB | +0.2 % | 132.6 MiB | +0.5 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 122 ms | -0.8 % | 206 ms | -1.6 % | 340.2 MiB | -0.0 % | 419.0 MiB | +5.9 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | -0.2 % | 70 ms | -10.3 % | 39.6 MiB | +0.3 % | 81.1 MiB | -2.1 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 ms | -0.2 % | 21.8 ms | +0.1 % | 28.8 MiB | -0.1 % | 89.7 MiB | -2.2 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.66 ms | -0.4 % | 23 ms | -0.9 % | 24.1 MiB | -0.1 % | 95.7 MiB | -4.5 % | **0.84** |  |
| WideScan | hardwoodColumnar | 102 ms | +0.3 % | 209 ms | -0.9 % | 221.9 MiB | -2.9 % | 412.4 MiB | +23.8 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.6 ms |  | 400 ms |  | 135.0 MiB |  | 433.4 MiB |  | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 20.6 ms | +0.9 % | 93.5 ms | -1.0 % | 84.0 MiB | +0.3 % | 143.0 MiB | +1.2 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 55.9 ms | +0.5 % | 122 ms | -0.8 % | 122.2 MiB | +0.1 % | 167.1 MiB | +1.2 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
