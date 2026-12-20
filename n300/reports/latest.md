# Nightly 2026-12-20

| | |
|---|---|
| Version | 1.1.0-main1ce84bf-SNAPSHOT |
| Commit | [1ce84bf4b](https://github.com/hardwood-hq/hardwood/commit/1ce84bf4be332cbcb91d21f139597ad283a1d74c) |
| Run | 2026-12-20T03:02:12+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 56 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 220 ms | +0.8 % | 1,640 ms | +0.5 % | 369.8 MiB | +0.1 % | 159.8 MiB | -1.3 % | 0.52 |  |
| BinaryScan | hardwoodRowStrings | 1,011 ms | +0.9 % | 2,525 ms | +1.0 % | 768.2 MiB | +0.1 % | 293.1 MiB | +0.9 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.401 ms | +1.0 % | 0.623 ms | -0.2 % | 39.2 KiB | -0.0 % | 71.2 MiB | -0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.1 % | 52.4 ms | -0.1 % | 11.6 MiB | +0.9 % | 83.8 MiB | +2.5 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 43 ms | -0.8 % | 145 ms | +1.8 % | 32.8 MiB | -0.4 % | 101.1 MiB | +3.1 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -0.1 % | 87.2 ms | +0.0 % | 40.7 MiB | -0.0 % | 84.8 MiB | +1.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.83 ms | +3.5 % | 20.9 ms | +0.3 % | 6.0 MiB | +0.0 % | 76.6 MiB | +2.3 % | 0.35 |  |
| Filter | hardwoodRowReader[matchAll] | 37.1 ms | +0.1 % | 97.5 ms | -1.0 % | 29.6 MiB | -0.0 % | 76.8 MiB | -3.7 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.02 ms | -0.0 % | 20.2 ms | +0.9 % | 5.4 MiB | +0.2 % | 73.9 MiB | -0.9 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | -0.0 % | 50.7 ms | +0.2 % | 31.8 MiB | -0.0 % | 89.6 MiB | +19.5 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.6 % | 55.9 ms | -0.3 % | 31.9 MiB | -0.0 % | 90.6 MiB | -0.5 % | **0.95** |  |
| FlatScan | columnarDrain | 127 ms | -4.5 % | 850 ms | -2.4 % | 541.5 MiB | +0.0 % | 411.7 MiB | -5.1 % | 0.27 |  |
| FlatScan | hardwoodColumnar | 254 ms | +0.1 % | 1,035 ms | -0.5 % | 610.1 MiB | +0.2 % | 398.9 MiB | -3.0 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 398 ms | +0.2 % | 1,100 ms | +0.3 % | 292.5 MiB | +0.0 % | 1.7 GiB | +88.5 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.3 ms | +0.3 % | 136 ms | -0.3 % | 95.9 MiB | -0.0 % | 188.5 MiB | +1.9 % | 0.56 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.1 ms | -0.2 % | 279 ms | -0.0 % | 99.3 MiB | +0.0 % | 213.1 MiB | -1.9 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.5 ms | -0.6 % | 609 ms | -1.4 % | 74.3 MiB | +0.0 % | 215.4 MiB | -2.9 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 197 ms | -0.1 % | 1,233 ms | -0.3 % | 170.9 MiB | +0.1 % | 252.8 MiB | -0.6 % | 0.77 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | -0.1 % | 63.8 ms | -0.8 % | 32.4 MiB | -0.0 % | 84.1 MiB | -2.0 % | **0.82** | not settled |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 ms | +0.1 % | 84 ms | -0.7 % | 44.2 MiB | -0.0 % | 98.9 MiB | +2.3 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 25.7 ms | +0.5 % | 166 ms | +0.1 % | 101.7 MiB | +0.5 % | 116.0 MiB | +6.8 % | 0.71 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.4 ms | -0.9 % | 172 ms | -2.7 % | 120.5 MiB | -0.0 % | 115.0 MiB | -0.4 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +0.1 % | 90.8 ms | +0.0 % | 29.7 MiB | +0.1 % | 98.2 MiB | -4.1 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 ms | +0.0 % | 94.6 ms | +0.4 % | 29.4 MiB | +0.1 % | 101.9 MiB | +1.9 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 133 ms | -0.3 % | 236 ms | +0.0 % | 83.0 MiB | +0.0 % | 122.7 MiB | +12.5 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 ms | +0.2 % | 202 ms | -0.4 % | 83.2 MiB | +0.6 % | 120.0 MiB | -6.0 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 91.8 ms | -0.0 % | 533 ms | -0.3 % | 268.2 MiB | -0.1 % | 160.0 MiB | +0.2 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 170 ms | +1.1 % | 572 ms | +0.3 % | 80.4 MiB | -0.2 % | 229.7 MiB | -8.7 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,501 ms | -7.2 % | 18,520 ms | -1.2 % | 6.2 GiB | -0.1 % | 247.0 MiB | +4.5 % | 0.34 |  |
| NestedScan | hardwoodRowReaderGeneric | 393 ms | +0.3 % | 883 ms | +1.5 % | 308.2 MiB | -0.4 % | 650.6 MiB | -15.5 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 414 ms | -0.5 % | 850 ms | -4.1 % | 255.3 MiB | -0.3 % | 416.1 MiB | -43.5 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 49.2 ms | -5.8 % | 334 ms | -7.1 % | 126.7 MiB | -0.0 % | 88.5 MiB | +1.9 % | **0.82** |  |
| NullableScan | hardwoodColumns[50] | 45.3 ms | +0.2 % | 250 ms | -9.2 % | 123.8 MiB | +0.0 % | 119.7 MiB | +14.6 % | **0.90** | not settled |
| OneBrc | hardwoodColumnIds | 1,307 ms | -0.2 % | 2,520 ms | +0.0 % | 1.1 GiB | -0.0 % | 145.6 MiB | +0.9 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 494 ms | +0.5 % | 3,589 ms | +0.7 % | 1.1 GiB | +0.0 % | 876.8 MiB | +1.3 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 313 ms | +0.6 % | 105 ms | -23.6 % | 21.6 MiB | -0.1 % | 73.1 MiB | -0.6 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | +0.2 % | 55 ms | +3.1 % | 7.2 MiB | +0.3 % | 74.1 MiB | +0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 517 ms | +9.7 % | 1,067 ms | -1.2 % | 468.2 MiB | -0.1 % | 194.1 MiB | +1.5 % | 0.22 |  |
| S3Scan | hardwoodProjectedScan | 175 ms | -0.2 % | 242 ms | -12.1 % | 105.4 MiB | -0.0 % | 126.5 MiB | -4.4 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 248 ms | +2.1 % | 772 ms | +12.6 % | 370.6 MiB | +17.3 % | 301.1 MiB | -5.7 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 310 ms | +0.3 % | 325 ms | -2.3 % | 39.7 MiB | +0.1 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 ms | +1.8 % | 73 ms | +0.6 % | 27.6 MiB | -0.0 % | 84.0 MiB | -0.1 % | 0.60 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | +0.3 % | 89.2 ms | +2.5 % | 21.8 MiB | -0.3 % | 85.0 MiB | +8.0 % | **0.82** |  |
| WideScan | hardwoodColumnar | 356 ms | +0.9 % | 583 ms | -0.6 % | 223.0 MiB | +0.1 % | 571.1 MiB | +8.2 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 270 ms | -1.0 % | 1,270 ms | +1.2 % | 131.3 MiB | -0.0 % | 424.1 MiB | +4.7 % | 0.61 |  |
| Write | hardwoodColumnar[ZSTD] | 97.3 ms | +0.5 % | 414 ms | +3.2 % | 81.4 MiB | -0.1 % | 142.0 MiB | +0.6 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 237 ms |  | 520 ms |  | 119.9 MiB |  |  |  | **0.88** | not settled |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodDefault[matchAll]: alloc_bytes -50.3 % from 4e51455c6 to 5f5b27b66
- **improvement** NestedColumnScanBenchmark.hardwoodColumnReaders: wall_ms -9.5 % from 08343e2a0 to bbed492ec
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: wall_ms -5.4 % from 714f4834f to d2473fae0
