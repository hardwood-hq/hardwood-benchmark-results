# Nightly 2026-12-20

| | |
|---|---|
| Version | 1.1.0-main1ce84bf-SNAPSHOT |
| Commit | [1ce84bf4b](https://github.com/hardwood-hq/hardwood/commit/1ce84bf4be332cbcb91d21f139597ad283a1d74c) |
| Run | 2026-12-20T03:00:16+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 49 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | -0.1 % | 350 ms | -0.7 % | 388.4 MiB | -0.1 % | 190.3 MiB | -2.4 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 223 ms | +0.2 % | 568 ms | +0.0 % | 786.5 MiB | +0.1 % | 280.7 MiB | +0.3 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0974 ms | +0.1 % | 0.165 ms | +0.7 % | 39.3 KiB | -0.3 % | 72.1 MiB | +0.6 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.21 ms | +0.5 % | 14.5 ms | +0.6 % | 13.8 MiB | +0.3 % | 86.4 MiB | -5.0 % | 0.50 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.7 ms | -1.9 % | 37.4 ms | -1.0 % | 38.1 MiB | +0.1 % | 108.6 MiB | -5.2 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.85 ms | -0.1 % | 30.5 ms | -0.5 % | 41.9 MiB | +0.0 % | 94.7 MiB | -1.7 % | **0.80** |  |
| Filter | hardwoodDefault[selective] | 1.06 ms | +2.4 % | 5.17 ms | +1.3 % | 6.8 MiB | -0.2 % | 78.2 MiB | +0.6 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.1 % | 30.7 ms | +0.0 % | 30.8 MiB | -0.0 % | 118.7 MiB | -9.8 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.28 ms | -0.8 % | 5.33 ms | -0.5 % | 6.0 MiB | +0.1 % | 75.9 MiB | -0.2 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.83 ms | -0.6 % | 14.6 ms | -1.0 % | 31.8 MiB | -0.0 % | 87.2 MiB | -1.0 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.58 ms | -0.1 % | 14.7 ms | -1.4 % | 31.9 MiB | +0.0 % | 88.2 MiB | +1.1 % | **0.97** |  |
| FlatScan | columnarDrain | 29.9 ms | -1.1 % | 322 ms | -0.4 % | 557.4 MiB | -0.1 % | 559.8 MiB | +2.2 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.1 ms | +0.1 % | 335 ms | -0.5 % | 625.4 MiB | +0.2 % | 472.6 MiB | +6.7 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.5 ms | -0.0 % | 364 ms | +0.9 % | 312.9 MiB | +0.1 % | 594.8 MiB | -5.0 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.07 ms | +0.0 % | 42.3 ms | +0.3 % | 96.7 MiB | -0.0 % | 251.0 MiB | +3.0 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | -0.2 % | 72 ms | -0.1 % | 93.6 MiB | +0.0 % | 252.1 MiB | +1.3 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 ms | -1.3 % | 162 ms | +0.9 % | 79.8 MiB | +0.1 % | 310.7 MiB | +6.7 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.5 ms | -0.6 % | 299 ms | +1.1 % | 200.4 MiB | +0.2 % | 331.2 MiB | +0.8 % | 0.74 |  |
| MixedRead | hardwoodColumnIdCity | 3.04 ms | +0.3 % | 23.7 ms | +1.6 % | 32.4 MiB | -0.0 % | 98.2 MiB | -1.7 % | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.49 ms | +0.1 % | 27.5 ms | -0.2 % | 44.2 MiB | -0.0 % | 97.4 MiB | -5.5 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.13 ms | +0.5 % | 61.3 ms | +0.4 % | 97.7 MiB | +0.0 % | 124.2 MiB | -9.5 % | **0.86** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 ms | -0.5 % | 55.4 ms | -1.0 % | 120.1 MiB | -0.2 % | 119.7 MiB | -5.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.57 ms | -0.0 % | 26.3 ms | +0.6 % | 30.4 MiB | +0.1 % | 104.8 MiB | -2.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.2 ms | +0.3 % | 29 ms | -0.3 % | 30.5 MiB | +0.0 % | 107.9 MiB | +1.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.4 % | 79.6 ms | -1.4 % | 82.6 MiB | -0.1 % | 122.4 MiB | -1.8 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | -0.0 % | 69.7 ms | -0.8 % | 82.7 MiB | -0.2 % | 141.0 MiB | +22.5 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | +0.1 % | 202 ms | +0.0 % | 270.0 MiB | -0.0 % | 436.8 MiB | +3.0 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.1 % | 221 ms | +0.0 % | 82.9 MiB | -0.1 % | 229.1 MiB | -0.8 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 500 ms | -3.6 % | 5,662 ms | +0.9 % | 6.3 GiB | +0.4 % | 351.8 MiB | +7.7 % | 0.58 |  |
| NestedScan | hardwoodRowReaderGeneric | 102 ms | -0.2 % | 254 ms | -0.4 % | 315.5 MiB | +0.0 % | 419.2 MiB | +0.1 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 105 ms | -1.3 % | 255 ms | +0.4 % | 262.0 MiB | -0.2 % | 338.5 MiB | -3.8 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.6 % | 103 ms | -3.5 % | 130.5 MiB | +0.0 % | 109.1 MiB | -1.7 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.4 % | 80.6 ms | -5.4 % | 126.2 MiB | -0.0 % | 154.4 MiB | +5.3 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.1 % | 650 ms | +0.3 % | 1.1 GiB | +0.0 % | 154.4 MiB | +1.4 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | +0.0 % | 1,183 ms | -0.2 % | 1.2 GiB | +0.0 % | 1.3 GiB | +82.9 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.0 % | 30 ms | +0.0 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.7 ms | -0.4 % | 23.3 ms | +0.0 % | 7.1 MiB | +0.4 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 181 ms | -0.4 % | 245 ms | +0.0 % | 476.3 MiB | +0.1 % | 199.4 MiB | -2.1 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms | -0.2 % | 62.2 ms | -1.8 % | 105.9 MiB | -0.0 % | 127.2 MiB | -5.5 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | -0.3 % | 207 ms | -2.6 % | 340.3 MiB | +0.0 % | 403.4 MiB | +2.5 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 213 ms | +0.2 % | 90 ms | +25.0 % | 39.6 MiB | -0.1 % | 82.4 MiB | +1.3 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.0 % | 21.7 ms | -0.1 % | 28.8 MiB | +0.0 % | 92.9 MiB | +2.9 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.72 ms | -0.1 % | 23 ms | -0.2 % | 24.2 MiB | +0.0 % | 96.5 MiB | -4.0 % | **0.84** |  |
| WideScan | hardwoodColumnar | 104 ms | +0.2 % | 210 ms | -0.9 % | 223.2 MiB | +0.5 % | 426.9 MiB | +2.5 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.7 ms | -0.9 % | 394 ms | -1.1 % | 135.0 MiB | +0.0 % | 381.1 MiB | -10.2 % | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 20.4 ms | -0.3 % | 91.6 ms | +0.2 % | 84.0 MiB | -0.0 % | 139.8 MiB | +0.3 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 54.8 ms | -0.5 % | 115 ms | -0.9 % | 122.2 MiB | +0.0 % | 165.3 MiB | -9.9 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** NullableScanBenchmark.hardwoodColumns[50]: cpu_ms -6.1 % from bbed492ec to 271778eef
