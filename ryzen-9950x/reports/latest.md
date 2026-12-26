# Nightly 2026-12-26

| | |
|---|---|
| Version | 1.2.0-main8963629-SNAPSHOT |
| Commit | [8963629ad](https://github.com/hardwood-hq/hardwood/commit/8963629ad9220c29c7cfe277f9d402288a60e39b) |
| Run | 2026-12-26T03:00:15+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 52 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.9 ms | +0.8 % | 360 ms | +0.9 % | 388.8 MiB | +0.0 % | 175.4 MiB | -1.3 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 220 ms | -1.1 % | 574 ms | +0.3 % | 785.7 MiB | -0.0 % | 283.6 MiB | -0.0 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0966 ms | -1.1 % | 0.164 ms | -0.5 % | 39.8 KiB | +0.7 % | 71.7 MiB | -0.1 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.22 ms | +0.2 % | 14.6 ms | -0.8 % | 13.8 MiB | +0.2 % | 88.5 MiB | -0.1 % | 0.53 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.6 ms | -3.5 % | 37.1 ms | -1.6 % | 38.0 MiB | -0.0 % | 116.1 MiB | +2.5 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.2 % | 30.6 ms | +0.2 % | 41.9 MiB | -0.0 % | 92.3 MiB | -3.4 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.1 % | 5.05 ms | -0.6 % | 6.0 MiB | -11.5 % | 78.3 MiB | +0.6 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.21 ms | +0.5 % | 31.1 ms | +1.1 % | 30.8 MiB | +0.0 % | 117.8 MiB | -7.3 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | +0.3 % | 5.28 ms | -0.9 % | 6.0 MiB | -0.3 % | 76.5 MiB | +0.6 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.9 ms | +1.3 % | 15 ms | +2.1 % | 31.8 MiB | +0.0 % | 89.1 MiB | +0.2 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.6 ms | +0.1 % | 15.5 ms | +2.3 % | 31.9 MiB | +0.0 % | 85.2 MiB | -5.0 % | **0.96** |  |
| FlatScan | columnarDrain | 30.3 ms | +1.1 % | 325 ms | +0.9 % | 558.0 MiB | +0.1 % | 524.9 MiB | -3.6 % | 0.31 |  |
| FlatScan | hardwoodColumnar | 54.8 ms | +0.8 % | 342 ms | +0.9 % | 624.9 MiB | -0.0 % | 456.3 MiB | -4.7 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 84.9 ms | -0.7 % | 367 ms | -0.2 % | 312.9 MiB | -0.1 % | 603.7 MiB | -12.2 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.11 ms | +1.2 % | 42.4 ms | +1.6 % | 96.7 MiB | +0.0 % | 247.9 MiB | +1.6 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 ms | +0.2 % | 72.2 ms | +0.2 % | 93.6 MiB | +0.0 % | 248.6 MiB | -1.4 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17 ms | +4.4 % | 154 ms | -3.6 % | 80.0 MiB | +0.1 % | 288.8 MiB | -0.6 % | **0.89** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28.2 ms | -3.9 % | 271 ms | -4.7 % | 198.0 MiB | -0.9 % | 354.6 MiB | +6.2 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 3.01 ms | +1.3 % | 22.5 ms | -1.6 % | 32.4 MiB | +0.0 % | 94.9 MiB | -2.6 % | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.2 ms | -2.0 % | 29.4 ms | +4.0 % | 40.1 MiB | -4.8 % | 125.4 MiB | +18.4 % | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 6.15 ms | +0.8 % | 61.7 ms | -0.2 % | 97.8 MiB | -0.0 % | 124.4 MiB | +2.0 % | **0.85** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 ms | -1.6 % | 57 ms | +0.5 % | 111.9 MiB | -6.8 % | 133.5 MiB | +6.8 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.56 ms | -0.0 % | 26.6 ms | +0.3 % | 30.3 MiB | +0.1 % | 106.3 MiB | -6.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.16 ms | -0.2 % | 29.2 ms | +0.0 % | 30.5 MiB | +0.0 % | 103.3 MiB | -2.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | +0.9 % | 83 ms | +2.3 % | 82.1 MiB | -0.4 % | 108.5 MiB | -3.0 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | -0.3 % | 70.6 ms | -0.4 % | 82.8 MiB | -0.1 % | 127.1 MiB | -5.0 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.2 ms | +1.3 % | 205 ms | +1.1 % | 270.0 MiB | +0.0 % | 443.5 MiB | +5.8 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.3 % | 222 ms | +0.4 % | 83.0 MiB | +0.1 % | 229.9 MiB | -4.6 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 501 ms | +0.8 % | 5,748 ms | +0.9 % | 6.3 GiB | +0.0 % | 347.6 MiB | -1.8 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 97.2 ms | -1.5 % | 250 ms | -0.4 % | 314.9 MiB | -0.1 % | 417.7 MiB | +0.2 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 90.2 ms | -11.1 % | 231 ms | -6.5 % | 262.3 MiB | +0.0 % | 378.4 MiB | -12.1 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.2 % | 104 ms | +0.7 % | 130.5 MiB | +0.0 % | 110.3 MiB | -1.6 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.2 % | 80.6 ms | +0.8 % | 126.3 MiB | +0.0 % | 145.0 MiB | -1.5 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.0 % | 653 ms | +0.5 % | 1.1 GiB | +0.0 % | 150.9 MiB | -1.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.9 ms | +0.2 % | 1,186 ms | +0.1 % | 1.2 GiB | +0.0 % | 535.5 MiB | -27.8 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | +0.1 % | 30 ms | +9.1 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82.1 ms | +0.5 % | 22.3 ms | +0.0 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 164 ms | +0.2 % | 250 ms | +4.2 % | 475.2 MiB | +0.0 % | 205.7 MiB | -4.1 % | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | +0.1 % | 66.7 ms | +0.0 % | 105.8 MiB | -0.0 % | 138.1 MiB | +5.3 % | 0.07 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms | -0.1 % | 197 ms | -1.1 % | 340.1 MiB | +0.0 % | 383.1 MiB | +6.4 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms | -0.4 % | 82 ms | +13.9 % | 39.7 MiB | +0.0 % | 82.9 MiB | +0.4 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.5 ms | +0.7 % | 271 ms | +0.6 % | 58.8 MiB | +1.1 % | 186.7 MiB | +4.3 % | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.25 ms | +0.5 % | 21.6 ms | -0.3 % | 27.7 MiB | -3.9 % | 98.6 MiB | +3.8 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms | -0.0 % | 23.1 ms | +0.2 % | 24.1 MiB | -0.2 % | 97.0 MiB | -1.3 % | **0.84** |  |
| WideScan | hardwoodColumnar | 107 ms | +2.4 % | 221 ms | +4.7 % | 224.4 MiB | +1.0 % | 321.0 MiB | -19.8 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.9 ms | -0.7 % | 376 ms | -0.8 % | 136.5 MiB | +0.6 % | 390.5 MiB | -6.8 % | 0.64 |  |
| Write | hardwoodColumnar[ZSTD] | 20.2 ms | -0.0 % | 89.8 ms | -0.9 % | 82.3 MiB | -0.3 % | 139.2 MiB | -0.8 % | 0.79 |  |
| Write | hardwoodRow[ZSTD] | 49.7 ms | -7.3 % | 108 ms | -4.3 % | 120.7 MiB | -0.0 % | 161.0 MiB | -0.3 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: wall_ms -14.9 % from db44d4fd0 to 495da97b3
