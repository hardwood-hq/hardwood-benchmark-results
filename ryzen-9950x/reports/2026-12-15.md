# Nightly 2026-12-15

| | |
|---|---|
| Version | 1.1.0-mainf5aefc0-SNAPSHOT |
| Commit | [f5aefc0b6](https://github.com/hardwood-hq/hardwood/commit/f5aefc0b646a14a8aadeee679c4f81f97eddcd32) |
| Run | 2026-12-15T06:59:20+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 48 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | +0.0 % | 359 ms | +0.4 % | 388.4 MiB | -0.0 % | 184.5 MiB | +0.3 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | +0.3 % | 576 ms | +0.7 % | 785.7 MiB | -0.0 % | 291.0 MiB | +1.9 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0979 ms | -0.5 % | 0.165 ms | -0.2 % | 39.4 KiB | -0.7 % | 71.7 MiB | -0.1 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.21 ms | -6.4 % | 14.6 ms | -3.2 % | 13.8 MiB | -4.7 % | 87.2 MiB | -3.3 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.9 ms | -0.8 % | 37.8 ms | -1.0 % | 38.1 MiB | -0.0 % | 115.8 MiB | +0.8 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.1 % | 30.5 ms | -0.3 % | 41.9 MiB | -0.0 % | 94.5 MiB | -1.6 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | -0.1 % | 5.12 ms | +0.5 % | 6.8 MiB | -0.3 % | 77.7 MiB | +0.4 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.14 ms | -0.3 % | 30.7 ms | -0.0 % | 30.8 MiB | -0.1 % | 134.1 MiB | +12.9 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.32 ms | +0.2 % | 5.34 ms | -0.1 % | 6.1 MiB | -0.1 % | 75.2 MiB | -1.3 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms | -0.4 % | 14.7 ms | +0.2 % | 31.8 MiB | -0.0 % | 88.1 MiB | +0.8 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.59 ms | -0.1 % | 14.9 ms | -0.2 % | 31.9 MiB | -0.0 % | 93.5 MiB | +5.9 % | **0.96** |  |
| FlatScan | columnarDrain | 30.3 ms | -3.3 % | 322 ms | -0.8 % | 557.8 MiB | -0.1 % | 536.5 MiB | -0.1 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 53.9 ms | -8.4 % | 337 ms | -1.3 % | 623.8 MiB | -0.1 % | 432.2 MiB | -1.5 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.5 ms | -2.9 % | 360 ms | -1.4 % | 311.7 MiB | -0.3 % | 2.0 GiB | +237.6 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 6.98 ms | -1.1 % | 41.5 ms | -4.4 % | 96.7 MiB | -1.4 % | 247.9 MiB | +0.7 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | +0.2 % | 71.9 ms | +0.1 % | 93.6 MiB | -0.1 % | 250.5 MiB | +1.0 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.3 ms | -1.1 % | 164 ms | +2.6 % | 79.9 MiB | +0.3 % | 289.9 MiB | -3.0 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.1 ms | +0.7 % | 287 ms | -1.8 % | 199.3 MiB | -0.2 % | 323.1 MiB | -2.5 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.03 ms | +0.2 % | 24 ms | +1.8 % | 32.4 MiB | -0.1 % | 100.9 MiB | +2.0 % | **0.85** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 ms | -0.6 % | 27.8 ms | -0.2 % | 44.2 MiB | -0.0 % | 103.0 MiB | +1.0 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.13 ms | -0.6 % | 61.5 ms | -0.7 % | 97.7 MiB | -0.3 % | 140.2 MiB | +15.4 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.9 ms | +7.5 % | 58 ms | +3.0 % | 119.8 MiB | -0.4 % | 127.8 MiB | -2.4 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.57 ms | +0.1 % | 26.4 ms | -0.4 % | 30.3 MiB | -0.1 % | 105.7 MiB | -0.8 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.18 ms | -0.2 % | 29.3 ms | -0.1 % | 30.5 MiB | -0.1 % | 105.3 MiB | -2.2 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.3 % | 80.7 ms | +0.0 % | 82.7 MiB | -0.1 % | 123.7 MiB | -5.3 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 ms | -0.8 % | 70.6 ms | -0.6 % | 82.8 MiB | -0.2 % | 107.1 MiB | -20.6 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.3 % | 202 ms | -0.4 % | 270.0 MiB | -0.0 % | 471.3 MiB | +14.0 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | -0.1 % | 221 ms | -0.2 % | 83.0 MiB | -0.1 % | 220.5 MiB | -5.9 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 518 ms | -0.8 % | 5,535 ms | -2.2 % | 6.2 GiB | +0.1 % | 297.8 MiB | -4.2 % | 0.49 |  |
| NestedScan | hardwoodRowReaderGeneric | 102 ms | -7.8 % | 252 ms | -4.2 % | 315.5 MiB | -5.8 % | 390.5 MiB | +7.2 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 105 ms | -5.6 % | 252 ms | -4.7 % | 262.4 MiB | -6.8 % | 360.4 MiB | -14.4 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.1 % | 108 ms | +0.3 % | 130.5 MiB | -0.1 % | 106.7 MiB | -1.7 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | -0.0 % | 86.3 ms | +0.3 % | 126.3 MiB | -0.0 % | 146.6 MiB | -0.6 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | +0.1 % | 647 ms | -0.3 % | 1.1 GiB | -0.0 % | 158.9 MiB | +2.8 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.1 % | 1,186 ms | +0.1 % | 1.2 GiB | -0.0 % | 778.9 MiB | -35.3 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.1 % | 32.5 ms | +8.3 % | 21.6 MiB | +0.2 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.8 ms | -0.3 % | 23.3 ms | +0.0 % | 7.1 MiB | +0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 181 ms | -0.2 % | 245 ms | -1.3 % | 476.1 MiB | +0.0 % | 195.8 MiB | -0.5 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms | -0.5 % | 64.4 ms | +0.0 % | 105.9 MiB | +0.0 % | 134.6 MiB | +2.1 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 ms | +1.4 % | 211 ms | +1.1 % | 340.2 MiB | -0.0 % | 412.2 MiB | +4.1 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 213 ms | +0.3 % | 70 ms | -10.3 % | 39.6 MiB | +0.4 % | 81.1 MiB | -2.1 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 ms | +0.1 % | 21.8 ms | +0.1 % | 28.8 MiB | -0.1 % | 88.4 MiB | -3.7 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.69 ms | +0.2 % | 23.1 ms | -0.8 % | 24.1 MiB | -0.1 % | 102.0 MiB | +1.8 % | **0.84** |  |
| WideScan | hardwoodColumnar | 104 ms | +1.7 % | 215 ms | +1.9 % | 223.3 MiB | -2.3 % | 423.0 MiB | +27.0 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.7 ms |  | 398 ms |  | 135.0 MiB |  | 443.2 MiB |  | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms | +0.4 % | 93.5 ms | -1.0 % | 84.0 MiB | +0.3 % | 141.0 MiB | -0.2 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 55.7 ms | +0.2 % | 121 ms | -1.7 % | 122.3 MiB | +0.1 % | 158.3 MiB | -4.1 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: wall_ms -87.5 % from 29c1af9c1 to c37196860
