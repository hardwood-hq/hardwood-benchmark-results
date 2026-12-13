# Nightly 2026-12-13

| | |
|---|---|
| Version | 1.1.0-main8b72a5e-SNAPSHOT |
| Commit | [8b72a5e4c](https://github.com/hardwood-hq/hardwood/commit/8b72a5e4ce509be66bf48391fd631ecce4f0abda) |
| Run | 2026-12-13T03:00:17+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 47 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | +0.1 % | 359 ms | +0.8 % | 388.3 MiB | -0.1 % | 248.7 MiB | +35.9 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 220 ms | -0.7 % | 570 ms | -0.7 % | 786.3 MiB | +0.0 % | 291.2 MiB | +2.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0981 ms | -0.1 % | 0.165 ms | +0.0 % | 39.5 KiB | +0.1 % | 71.7 MiB | -0.2 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.36 ms | -0.3 % | 15.2 ms | +2.4 % | 14.4 MiB | +0.1 % | 92.3 MiB | +2.3 % | 0.57 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +0.6 % | 37.9 ms | +0.3 % | 38.1 MiB | -0.0 % | 109.8 MiB | -3.6 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.2 % | 30.6 ms | +0.1 % | 41.9 MiB | -0.1 % | 96.1 MiB | +1.6 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -1.0 % | 5.08 ms | -0.7 % | 6.8 MiB | -0.3 % | 77.5 MiB | -0.2 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.1 % | 30.7 ms | -0.3 % | 30.8 MiB | -0.1 % | 120.2 MiB | +1.2 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.32 ms | +0.5 % | 5.36 ms | +0.6 % | 6.1 MiB | +0.1 % | 75.0 MiB | -1.6 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | +0.1 % | 14.6 ms | -0.5 % | 31.8 MiB | -0.0 % | 89.5 MiB | +2.3 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.61 ms | +0.5 % | 15 ms | -0.2 % | 31.9 MiB | -0.1 % | 88.7 MiB | +2.3 % | **0.96** |  |
| FlatScan | columnarDrain | 31.3 ms | -0.0 % | 324 ms | -0.8 % | 558.2 MiB | +0.1 % | 536.9 MiB | +0.6 % | 0.45 |  |
| FlatScan | hardwoodColumnar | 58.5 ms | -0.6 % | 342 ms | +0.3 % | 623.9 MiB | -0.0 % | 420.1 MiB | -4.5 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 87.4 ms | -0.8 % | 364 ms | -0.2 % | 312.3 MiB | -0.1 % | 600.6 MiB | -30.8 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 ms | -0.4 % | 43.6 ms | -0.1 % | 98.0 MiB | -0.1 % | 246.1 MiB | -0.1 % | 0.74 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.47 ms | -0.2 % | 71.9 ms | +0.1 % | 93.6 MiB | -0.1 % | 242.6 MiB | -2.9 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.8 ms | +2.3 % | 157 ms | -3.5 % | 79.5 MiB | -0.3 % | 304.6 MiB | +4.0 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.8 ms | -0.1 % | 295 ms | +0.7 % | 199.7 MiB | -0.2 % | 332.6 MiB | +0.0 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.02 ms | -0.2 % | 23.4 ms | -0.8 % | 32.4 MiB | -0.0 % | 100.5 MiB | +2.8 % | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.48 ms | -7.3 % | 27.8 ms | -2.3 % | 44.2 MiB | -0.0 % | 102.6 MiB | +3.4 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.15 ms | -4.7 % | 62.1 ms | -9.6 % | 98.0 MiB | -0.7 % | 117.0 MiB | -9.4 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.3 ms | +1.5 % | 56.8 ms | -11.7 % | 120.3 MiB | -1.3 % | 125.1 MiB | -5.9 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.55 ms | +0.7 % | 26.5 ms | +0.5 % | 30.3 MiB | +0.0 % | 107.6 MiB | -3.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.36 ms | +2.7 % | 29.4 ms | +0.7 % | 30.5 MiB | +0.0 % | 105.9 MiB | -1.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.6 % | 80.7 ms | -11.9 % | 82.8 MiB | -0.9 % | 111.9 MiB | -14.7 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29 ms | +0.5 % | 70.9 ms | -11.6 % | 83.0 MiB | -1.0 % | 136.9 MiB | +4.3 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.8 ms | -0.8 % | 202 ms | -0.5 % | 270.0 MiB | -0.0 % | 406.6 MiB | -3.9 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.2 % | 221 ms | +0.0 % | 82.9 MiB | -0.2 % | 232.6 MiB | -0.8 % | **0.85** |  |
| NestedColumnScan | hardwoodColumnReaders | 519 ms | -0.4 % | 5,598 ms | -0.5 % | 6.2 GiB | +2.6 % | 299.4 MiB | -3.6 % | 0.48 |  |
| NestedScan | hardwoodRowReaderTyped | 31.9 ms | -20.5 % | 95.5 ms | -20.5 % | 119.0 MiB | -31.7 % | 208.1 MiB | -33.7 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | -0.0 % | 108 ms | -0.3 % | 130.5 MiB | -0.1 % | 106.2 MiB | -5.1 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +0.5 % | 85.9 ms | -0.6 % | 126.2 MiB | -0.1 % | 151.0 MiB | +2.3 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -1.8 % | 651 ms | -0.4 % | 1.1 GiB | -0.0 % | 158.7 MiB | +3.3 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.8 ms | +0.3 % | 1,186 ms | +0.0 % | 1.2 GiB | -0.0 % | 536.3 MiB | -55.2 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.1 % | 30 ms | +0.0 % | 21.6 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85 ms | +0.0 % | 22.5 ms | -3.6 % | 7.1 MiB | +0.4 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 180 ms | -0.9 % | 252 ms | +2.0 % | 475.9 MiB | -0.0 % | 229.3 MiB | +16.9 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | +0.3 % | 65.6 ms | +3.5 % | 105.8 MiB | -0.2 % | 121.2 MiB | -11.6 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 125 ms | +1.7 % | 219 ms | +4.7 % | 340.2 MiB | -0.0 % | 392.4 MiB | +7.8 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | +0.1 % | 72 ms | -5.3 % | 39.5 MiB | -0.1 % | 82.8 MiB | -0.4 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.27 ms | -1.0 % | 21.7 ms | -0.5 % | 28.8 MiB | -0.1 % | 93.1 MiB | +2.2 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.7 ms | +0.1 % | 23.2 ms | -0.3 % | 24.2 MiB | -0.0 % | 99.5 MiB | -1.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 102 ms | +1.5 % | 211 ms | +2.7 % | 224.3 MiB | -1.6 % | 333.1 MiB | +14.4 % | 0.75 |  |
| Write | hardwoodColumnar[ZSTD] | 20.6 ms | +0.6 % | 95.1 ms | +0.7 % | 83.8 MiB | +0.0 % | 140.1 MiB | -0.8 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 55.5 ms | -0.2 % | 123 ms | -0.4 % | 122.1 MiB | -0.0 % | 152.1 MiB | -9.3 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** DictionaryFilterBenchmark.hardwoodRowLtWide: wall_ms -84.6 % from 29c1af9c1 to c37196860
- **improvement** MixedReadBenchmark.hardwoodColumnIdTags: wall_ms -85.6 % from 29c1af9c1 to c37196860
- **improvement** MixedReadBenchmark.hardwoodRowIdCity: wall_ms -53.1 % from c44bfa9db to 163e440df
- **improvement** MixedReadBenchmark.hardwoodRowIdCity: cpu_ms -36.9 % from c37196860 to c44bfa9db
- **improvement** S3ScanBenchmark.hardwoodFixedSizeBloomLookup: wall_ms -66.4 % from 29c1af9c1 to c37196860
- **improvement** S3ScanBenchmark.hardwoodLargeBloomLookup: wall_ms -83.0 % from 29c1af9c1 to c37196860
