# Nightly 2026-12-27

| | |
|---|---|
| Version | 1.2.0-main02f634a-SNAPSHOT |
| Commit | [02f634a23](https://github.com/hardwood-hq/hardwood/commit/02f634a235a9f6d71018fac84c067b51e80ae5a8) |
| Run | 2026-12-27T03:00:16+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 52 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.7 ms | +0.1 % | 359 ms | +0.1 % | 388.6 MiB | -0.0 % | 191.4 MiB | +8.7 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | +0.1 % | 570 ms | -0.7 % | 785.6 MiB | -0.1 % | 279.8 MiB | -1.3 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0982 ms | +0.6 % | 0.165 ms | -0.1 % | 39.9 KiB | +0.0 % | 71.8 MiB | +0.0 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.2 ms | -0.4 % | 14.5 ms | -0.7 % | 13.8 MiB | -0.2 % | 85.8 MiB | -3.1 % | 0.52 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.8 ms | +1.3 % | 38 ms | +0.7 % | 38.0 MiB | -0.0 % | 112.9 MiB | -0.3 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.85 ms | -0.3 % | 30.7 ms | +0.3 % | 41.9 MiB | +0.0 % | 100.2 MiB | +4.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.4 % | 5.04 ms | -0.4 % | 6.0 MiB | +0.3 % | 76.7 MiB | -1.6 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.2 ms | +0.2 % | 30.7 ms | -0.3 % | 30.8 MiB | +0.0 % | 116.1 MiB | -2.5 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | +0.8 % | 5.32 ms | +0.7 % | 6.0 MiB | +0.5 % | 76.2 MiB | +0.2 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.88 ms | +0.6 % | 14.9 ms | +1.2 % | 31.8 MiB | +0.0 % | 87.4 MiB | -1.8 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.63 ms | +0.7 % | 15.3 ms | +1.1 % | 31.9 MiB | +0.0 % | 84.9 MiB | -5.3 % | **0.96** |  |
| FlatScan | columnarDrain | 30.2 ms | +0.6 % | 326 ms | +0.8 % | 557.9 MiB | +0.1 % | 525.8 MiB | -3.5 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.5 ms | -0.2 % | 343 ms | +1.2 % | 625.1 MiB | -0.0 % | 493.5 MiB | +3.0 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85.5 ms | -0.1 % | 364 ms | -0.9 % | 312.5 MiB | -0.2 % | 584.2 MiB | -15.1 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 ms | +0.8 % | 42.4 ms | +1.5 % | 96.7 MiB | +0.0 % | 242.6 MiB | -1.1 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 ms | -0.2 % | 72.1 ms | +0.1 % | 93.6 MiB | +0.0 % | 248.5 MiB | -1.3 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17 ms | +4.7 % | 154 ms | -3.4 % | 79.9 MiB | -0.0 % | 297.2 MiB | +2.9 % | **0.89** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28 ms | -1.7 % | 270 ms | -3.0 % | 198.2 MiB | -0.3 % | 356.2 MiB | +5.7 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 3.01 ms | +1.5 % | 22.3 ms | -1.9 % | 32.4 MiB | +0.0 % | 95.2 MiB | -2.0 % | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.16 ms | -0.8 % | 28.8 ms | +1.6 % | 40.0 MiB | -0.1 % | 131.4 MiB | +21.5 % | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 6.15 ms | +0.7 % | 62 ms | +0.4 % | 98.0 MiB | +0.1 % | 128.1 MiB | +3.0 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.2 ms | -0.1 % | 57.3 ms | +1.0 % | 111.9 MiB | -6.8 % | 141.3 MiB | +13.0 % | **0.94** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.55 ms | -0.1 % | 26.5 ms | -0.2 % | 30.3 MiB | +0.1 % | 103.3 MiB | -2.8 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.16 ms | -0.3 % | 29.3 ms | +0.3 % | 30.5 MiB | +0.1 % | 102.8 MiB | -3.1 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | +0.7 % | 82.2 ms | +0.9 % | 82.2 MiB | -0.0 % | 115.4 MiB | +3.4 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 ms | -0.7 % | 71.1 ms | +0.4 % | 82.4 MiB | -0.5 % | 137.2 MiB | +2.5 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.2 ms | +1.1 % | 203 ms | +0.3 % | 270.2 MiB | +0.1 % | 414.9 MiB | -1.8 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.1 % | 222 ms | +0.6 % | 82.8 MiB | -0.2 % | 227.9 MiB | -0.9 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 501 ms | +0.7 % | 5,740 ms | +0.8 % | 6.3 GiB | -0.0 % | 356.1 MiB | +0.6 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 99 ms | +0.6 % | 248 ms | -0.7 % | 315.1 MiB | -0.1 % | 414.0 MiB | -0.7 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 92.1 ms | +0.4 % | 235 ms | +1.2 % | 261.7 MiB | -0.2 % | 413.2 MiB | +9.2 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | -0.0 % | 103 ms | -0.1 % | 130.5 MiB | +0.0 % | 109.1 MiB | -1.1 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | +0.0 % | 80 ms | -0.2 % | 126.3 MiB | +0.0 % | 144.5 MiB | -1.7 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | +0.0 % | 651 ms | +0.2 % | 1.1 GiB | -0.0 % | 159.3 MiB | +5.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.9 ms | +0.2 % | 1,186 ms | +0.0 % | 1.2 GiB | +0.0 % | 507.4 MiB | -25.3 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | +0.1 % | 27.5 ms | -4.3 % | 21.5 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82 ms | +0.0 % | 22.3 ms | +0.0 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 163 ms | -0.3 % | 241 ms | -1.5 % | 475.1 MiB | -0.0 % | 222.9 MiB | +6.1 % | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | +0.3 % | 62.2 ms | -6.7 % | 106.0 MiB | +0.2 % | 131.6 MiB | -2.2 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms | +0.1 % | 198 ms | -0.0 % | 340.1 MiB | +0.0 % | 397.9 MiB | +7.1 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms | +0.0 % | 68 ms | -11.7 % | 39.7 MiB | -0.0 % | 83.0 MiB | +0.3 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.4 ms | -0.2 % | 270 ms | -0.2 % | 58.4 MiB | -0.3 % | 193.5 MiB | +7.9 % | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.1 % | 21.5 ms | -0.2 % | 27.7 MiB | -0.0 % | 100.3 MiB | +3.3 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.72 ms | -0.2 % | 23.1 ms | -0.2 % | 24.2 MiB | +0.1 % | 96.8 MiB | -0.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 105 ms | +1.2 % | 217 ms | +2.8 % | 224.4 MiB | +0.5 % | 322.2 MiB | -19.2 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.8 ms | +0.7 % | 376 ms | -0.2 % | 136.5 MiB | +0.6 % | 436.9 MiB | +4.2 % | 0.63 |  |
| Write | hardwoodColumnar[ZSTD] | 20.4 ms | +0.7 % | 90.4 ms | +0.4 % | 82.3 MiB | -0.3 % | 141.0 MiB | +1.3 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 49.8 ms | -7.1 % | 108 ms | -4.0 % | 120.6 MiB | -0.0 % | 171.0 MiB | +6.2 % | **0.84** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** S3ScanBenchmark.hardwoodProjectedScan: cpu_ms -6.7 % from 8963629ad to 02f634a23
- **improvement** WriteBenchmark.hardwoodRow[ZSTD]: wall_ms -7.4 % from ed34e989f to 8963629ad
