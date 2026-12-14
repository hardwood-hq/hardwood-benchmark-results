# Nightly 2026-12-14

| | |
|---|---|
| Version | 1.1.0-maina8cec26-SNAPSHOT |
| Commit | [a8cec26ae](https://github.com/hardwood-hq/hardwood/commit/a8cec26aee42a579c616d3b401c76bce9742b1c4) |
| Run | 2026-12-14T03:02:11+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 123 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 217 ms | +0.9 % | 1,626 ms | +1.5 % | 370.0 MiB | +0.1 % | 161.6 MiB | +3.7 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,010 ms | +0.6 % | 2,495 ms | +1.0 % | 767.9 MiB | +0.0 % | 298.6 MiB | +3.9 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.4 ms | -1.2 % | 0.627 ms | -2.2 % | 39.7 KiB | +0.5 % | 71.2 MiB | -0.8 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.2 ms | +1.0 % | 52.5 ms | +0.1 % | 11.7 MiB | +1.0 % | 85.1 MiB | +4.5 % | 0.42 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.6 ms | -0.6 % | 146 ms | +2.3 % | 33.1 MiB | +0.7 % | 109.2 MiB | +7.0 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -1.3 % | 87.3 ms | -3.4 % | 40.8 MiB | +0.1 % | 87.4 MiB | +2.8 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.67 ms | -1.7 % | 20.5 ms | +2.1 % | 6.0 MiB | -0.1 % | 75.5 MiB | +0.7 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.4 ms | +0.1 % | 95 ms | -3.3 % | 29.6 MiB | +0.1 % | 77.8 MiB | -4.3 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.09 ms | +0.6 % | 20.6 ms | +2.1 % | 5.3 MiB | -0.2 % | 72.8 MiB | -2.6 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | +0.6 % | 50.2 ms | +1.0 % | 31.8 MiB | +0.0 % | 73.1 MiB | -2.4 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | +0.1 % | 56.3 ms | +3.4 % | 31.9 MiB | +0.0 % | 79.4 MiB | -12.4 % | **0.95** |  |
| FlatScan | columnarDrain | 144 ms | +3.5 % | 920 ms | +2.9 % | 545.7 MiB | +0.9 % | 443.0 MiB | -0.4 % | 0.43 |  |
| FlatScan | hardwoodColumnar | 269 ms | +1.0 % | 1,072 ms | +3.6 % | 614.1 MiB | +0.9 % | 346.5 MiB | -16.2 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 431 ms | +1.1 % | 1,147 ms | +1.5 % | 298.4 MiB | +1.4 % | 1.5 GiB | -9.1 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32 ms | -1.6 % | 143 ms | -2.1 % | 99.2 MiB | +2.0 % | 181.7 MiB | -2.1 % | 0.55 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 ms | -0.1 % | 279 ms | +0.0 % | 99.3 MiB | +0.0 % | 227.9 MiB | +5.2 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 100 ms | +1.7 % | 618 ms | +1.5 % | 74.3 MiB | +0.0 % | 220.6 MiB | +3.4 % | 0.78 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 197 ms | +0.5 % | 1,223 ms | -0.8 % | 170.4 MiB | +0.0 % | 253.5 MiB | -0.1 % | 0.78 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | -0.6 % | 63.9 ms | -0.4 % | 32.4 MiB | +0.1 % | 84.9 MiB | -1.8 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 ms | +0.2 % | 83.5 ms | -2.2 % | 44.3 MiB | +0.1 % | 97.3 MiB | +1.4 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 25.3 ms | -3.7 % | 165 ms | -2.9 % | 100.6 MiB | -1.0 % | 104.9 MiB | -7.1 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.4 ms | +1.5 % | 179 ms | +2.3 % | 120.7 MiB | -1.0 % | 113.8 MiB | -4.5 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.8 ms | -0.0 % | 90.8 ms | +0.0 % | 29.7 MiB | +0.4 % | 97.8 MiB | -6.4 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 ms | +0.4 % | 95 ms | +1.1 % | 29.4 MiB | +0.2 % | 97.9 MiB | -1.9 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | -0.1 % | 236 ms | -1.6 % | 82.9 MiB | -1.2 % | 107.0 MiB | -1.2 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.1 ms | -0.4 % | 200 ms | -1.8 % | 83.2 MiB | -0.5 % | 114.3 MiB | -7.7 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 95 ms | +2.1 % | 536 ms | -0.3 % | 268.9 MiB | +0.1 % | 179.8 MiB | +10.8 % | 0.66 |  |
| NarrowScan | hardwoodRowReaderIndexed | 170 ms | +0.6 % | 572 ms | +0.3 % | 80.6 MiB | +0.2 % | 194.1 MiB | -24.2 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,882 ms | +6.5 % | 19,770 ms | +4.8 % | 6.9 GiB | +11.9 % | 215.8 MiB | -4.0 % | 0.37 |  |
| NestedScan | hardwoodRowReaderGeneric | 433 ms |  | 903 ms |  | 335.5 MiB |  | 693.1 MiB |  | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 448 ms |  | 907 ms |  | 282.3 MiB |  | 716.1 MiB |  | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 52.1 ms | -2.1 % | 360 ms | -0.6 % | 127.1 MiB | +0.2 % | 85.1 MiB | -2.9 % | 0.75 |  |
| NullableScan | hardwoodColumns[50] | 45.1 ms | -0.6 % | 275 ms | -0.7 % | 124.1 MiB | +0.2 % | 106.6 MiB | +5.8 % | **0.89** | not settled |
| OneBrc | hardwoodColumnIds | 1,324 ms | +1.2 % | 2,535 ms | +0.3 % | 1.1 GiB | +0.1 % | 143.9 MiB | +0.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 491 ms | -0.4 % | 3,575 ms | -0.5 % | 1.1 GiB | +0.1 % | 865.3 MiB | +26.5 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 307 ms | -0.5 % | 165 ms | +40.4 % | 21.7 MiB | +0.4 % | 73.4 MiB | +0.3 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 113 ms | +0.1 % | 53 ms | +0.0 % | 7.2 MiB | +0.4 % | 73.8 MiB | +0.3 % | 0.03 | not settled |
| S3Scan | hardwoodMultiFileScan | 471 ms | -3.9 % | 1,080 ms | -2.1 % | 468.9 MiB | +0.2 % | 181.1 MiB | -6.5 % | 0.25 |  |
| S3Scan | hardwoodProjectedScan | 175 ms | -0.4 % | 285 ms | +4.3 % | 105.7 MiB | +0.1 % | 124.0 MiB | -1.5 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 237 ms | -2.5 % | 650 ms | -6.1 % | 318.0 MiB | +0.6 % | 370.8 MiB | +13.2 % | 0.11 | not settled |
| S3Scan | hardwoodWideFilteredScan | 309 ms | +0.1 % | 320 ms | +1.6 % | 39.9 MiB | +0.8 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 ms | +2.3 % | 73.8 ms | +1.0 % | 27.6 MiB | +0.1 % | 85.0 MiB | +1.7 % | 0.60 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | -0.4 % | 87 ms | -0.6 % | 22.0 MiB | +0.5 % | 93.1 MiB | +2.6 % | **0.82** |  |
| WideScan | hardwoodColumnar | 65,933 ms | +18815.9 % | 70,340 ms | +12027.6 % | 136.8 GiB | +61230.2 % | 1015.3 MiB | +100.9 % | **0.97** |  |
| Write | hardwoodColumnar[ZSTD] | 101 ms | -0.8 % | 410 ms | +0.2 % | 81.4 MiB | -0.1 % | 139.8 MiB | +1.0 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 280 ms | +0.3 % | 608 ms | +0.4 % | 119.7 MiB | -0.0 % |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** FloatEncodingBenchmark.hardwoodRead[ZSTD][ALP]: alloc_bytes +1.9 % from 8b72a5e4c to a8cec26ae; side by side alloc_bytes +2.1 %
- **regression** WideScanBenchmark.hardwoodColumnar: alloc_bytes +49168.8 % from 8b72a5e4c to a8cec26ae; side by side alloc_bytes +62030.5 %
- **improvement** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes -9.3 % from 5f5b27b66 to 5f3b19115
- **improvement** MixedReadBenchmark.hardwoodColumnIdTagsFiltered: cpu_ms -57.5 % from 29c1af9c1 to c37196860
