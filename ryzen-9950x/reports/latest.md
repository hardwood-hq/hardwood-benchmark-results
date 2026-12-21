# Nightly 2026-12-21

| | |
|---|---|
| Version | 1.1.0-main1ce84bf-SNAPSHOT |
| Commit | [1ce84bf4b](https://github.com/hardwood-hq/hardwood/commit/1ce84bf4be332cbcb91d21f139597ad283a1d74c) |
| Run | 2026-12-21T03:00:06+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 49 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | -0.1 % | 352 ms | +0.2 % | 388.0 MiB | -0.2 % | 177.6 MiB | -8.9 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 223 ms | -0.0 % | 568 ms | +0.0 % | 785.3 MiB | -0.1 % | 283.6 MiB | +1.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.098 ms | +0.7 % | 0.165 ms | +0.6 % | 39.4 KiB | -0.1 % | 71.9 MiB | -0.1 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.24 ms | +1.9 % | 14.7 ms | +2.0 % | 13.8 MiB | +0.4 % | 86.9 MiB | -4.5 % | 0.54 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +0.7 % | 37.8 ms | -0.1 % | 38.0 MiB | -0.0 % | 113.2 MiB | -0.5 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.0 % | 30.5 ms | -0.5 % | 41.9 MiB | -0.0 % | 94.2 MiB | -2.2 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.05 ms | +0.9 % | 5.11 ms | -0.2 % | 6.8 MiB | +0.3 % | 77.8 MiB | +0.1 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.1 % | 30.4 ms | -1.1 % | 30.8 MiB | +0.0 % | 134.6 MiB | +5.5 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.3 ms | +1.9 % | 5.44 ms | +1.4 % | 6.0 MiB | +0.1 % | 76.2 MiB | +0.2 % | 0.50 |  |
| FixedSizeListScan | columnFast[768] | 2.84 ms | -0.3 % | 14.6 ms | +0.2 % | 31.8 MiB | +0.0 % | 87.8 MiB | +0.3 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.57 ms | -0.2 % | 14.9 ms | -0.1 % | 31.9 MiB | -0.0 % | 87.7 MiB | +0.6 % | **0.97** |  |
| FlatScan | columnarDrain | 29.9 ms | -0.6 % | 321 ms | -0.5 % | 557.3 MiB | -0.1 % | 540.4 MiB | -1.5 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.3 ms | +0.4 % | 338 ms | +0.5 % | 625.0 MiB | -0.0 % | 472.1 MiB | +0.5 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.2 ms | -0.3 % | 366 ms | +0.9 % | 312.5 MiB | -0.1 % | 611.5 MiB | +1.1 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 ms | -0.3 % | 42 ms | -0.7 % | 96.7 MiB | +0.0 % | 244.1 MiB | -1.0 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | -0.0 % | 72.1 ms | +0.1 % | 93.6 MiB | +0.0 % | 252.3 MiB | +1.1 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.8 ms | +1.6 % | 160 ms | -1.7 % | 79.8 MiB | +0.1 % | 311.0 MiB | +6.4 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30 ms | +1.0 % | 289 ms | -3.0 % | 199.7 MiB | -0.3 % | 334.0 MiB | +1.1 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.02 ms | -0.4 % | 23.3 ms | -0.3 % | 32.4 MiB | -0.0 % | 96.5 MiB | -1.7 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.46 ms | -0.4 % | 27.6 ms | +0.0 % | 44.2 MiB | +0.0 % | 105.8 MiB | +4.5 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.08 ms | -0.2 % | 61.2 ms | +0.1 % | 97.7 MiB | -0.0 % | 121.9 MiB | -6.5 % | **0.86** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.2 ms | +0.4 % | 56.2 ms | +0.6 % | 120.1 MiB | -0.0 % | 124.6 MiB | -0.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.56 ms | -0.0 % | 26.2 ms | +0.2 % | 30.3 MiB | -0.1 % | 122.9 MiB | +14.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 ms | +0.0 % | 29.1 ms | +0.3 % | 30.5 MiB | -0.0 % | 105.6 MiB | -1.2 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.4 % | 80.7 ms | +1.4 % | 82.5 MiB | -0.2 % | 123.5 MiB | -0.9 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | -0.0 % | 69.4 ms | -0.8 % | 82.8 MiB | -0.0 % | 126.6 MiB | -0.7 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.0 % | 202 ms | -0.0 % | 269.9 MiB | -0.0 % | 419.3 MiB | -1.1 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.1 % | 221 ms | -0.2 % | 82.9 MiB | +0.1 % | 242.9 MiB | +5.2 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 503 ms | +0.4 % | 5,716 ms | +0.9 % | 6.3 GiB | +0.0 % | 343.8 MiB | -2.3 % | 0.63 |  |
| NestedScan | hardwoodRowReaderGeneric | 103 ms | +0.4 % | 258 ms | +1.2 % | 315.6 MiB | +0.0 % | 407.1 MiB | -2.8 % | **0.98** | bimodal |
| NestedScan | hardwoodRowReaderTyped | 107 ms | +0.8 % | 256 ms | +0.8 % | 262.4 MiB | +0.1 % | 442.3 MiB | +27.0 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.5 % | 103 ms | -3.3 % | 130.5 MiB | +0.0 % | 105.2 MiB | -5.2 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.2 % | 81.2 ms | -4.5 % | 126.2 MiB | -0.0 % | 147.8 MiB | +0.7 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.0 % | 648 ms | -0.2 % | 1.1 GiB | -0.0 % | 152.9 MiB | +0.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.6 ms | -0.1 % | 1,184 ms | -0.1 % | 1.2 GiB | -0.0 % | 742.0 MiB | +4.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.0 % | 30 ms | +0.0 % | 21.6 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.9 ms | -0.1 % | 24.2 ms | +3.6 % | 7.1 MiB | -0.0 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 182 ms | -0.3 % | 247 ms | +0.7 % | 476.4 MiB | +0.1 % | 204.2 MiB | +0.3 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms | -0.3 % | 62.2 ms | +0.0 % | 105.7 MiB | -0.2 % | 135.6 MiB | +4.9 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | -0.6 % | 212 ms | +0.0 % | 340.3 MiB | -0.0 % | 389.8 MiB | -0.9 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 211 ms | -0.5 % | 70 ms | -16.7 % | 39.6 MiB | -0.1 % | 81.4 MiB | -0.3 % | 0.02 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.0 % | 21.7 ms | -0.1 % | 28.8 MiB | -0.0 % | 92.2 MiB | -0.6 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | +0.1 % | 23 ms | +0.3 % | 24.2 MiB | -0.1 % | 98.2 MiB | -1.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 104 ms | +0.3 % | 216 ms | +2.9 % | 223.2 MiB | +0.5 % | 400.1 MiB | -3.9 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 66 ms | +1.5 % | 399 ms | +0.9 % | 135.0 MiB | +0.0 % | 410.7 MiB | +2.0 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.4 ms | +0.1 % | 91.4 ms | -0.1 % | 84.0 MiB | -0.0 % | 141.6 MiB | +1.4 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 54.6 ms | -0.6 % | 115 ms | -0.5 % | 122.2 MiB | +0.0 % | 154.9 MiB | -11.2 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
