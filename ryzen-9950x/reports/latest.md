# Nightly 2026-12-16

| | |
|---|---|
| Version | 1.1.0-maind2473fa-SNAPSHOT |
| Commit | [d2473fae0](https://github.com/hardwood-hq/hardwood/commit/d2473fae09e5bd0fa4b63f044ccfc87f09a81c43) |
| Run | 2026-12-16T17:13:11+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 53 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | +0.2 % | 351 ms | -1.7 % | 388.4 MiB | -0.0 % | 194.9 MiB | +6.0 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | -0.3 % | 568 ms | -0.7 % | 785.8 MiB | +0.0 % | 279.4 MiB | -4.0 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0965 ms | -1.7 % | 0.164 ms | -0.7 % | 39.5 KiB | -0.5 % | 71.7 MiB | -0.0 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.18 ms | -6.9 % | 14.3 ms | -5.2 % | 13.6 MiB | -5.6 % | 92.4 MiB | +3.7 % | 0.52 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.9 ms | -0.6 % | 37.8 ms | -0.9 % | 38.1 MiB | -0.0 % | 115.9 MiB | +0.9 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.1 % | 30.6 ms | +0.3 % | 41.9 MiB | -0.0 % | 98.2 MiB | +3.8 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.3 % | 5.1 ms | +0.2 % | 6.8 MiB | +0.2 % | 78.7 MiB | +1.6 % | 0.32 | bimodal |
| Filter | hardwoodRowReader[matchAll] | 8.16 ms | -0.1 % | 30.5 ms | -0.8 % | 30.8 MiB | -0.0 % | 112.0 MiB | -6.8 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.32 ms | +0.5 % | 5.37 ms | +0.6 % | 6.1 MiB | -0.7 % | 76.0 MiB | -0.2 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.84 ms | -0.7 % | 14.5 ms | -1.1 % | 31.8 MiB | -0.0 % | 88.3 MiB | +1.0 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.55 ms | -0.9 % | 14.8 ms | -0.8 % | 31.9 MiB | +0.0 % | 90.6 MiB | +2.1 % | **0.97** |  |
| FlatScan | columnarDrain | 30.4 ms | -2.9 % | 323 ms | -0.2 % | 557.9 MiB | -0.0 % | 559.4 MiB | +4.2 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.2 ms | -7.8 % | 334 ms | -2.2 % | 623.9 MiB | -0.0 % | 441.5 MiB | +2.2 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 86.4 ms | -1.8 % | 361 ms | -0.9 % | 312.5 MiB | +0.1 % | 592.8 MiB | -1.8 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 ms |  | 42.4 ms |  | 96.7 MiB |  | 239.6 MiB |  | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 ms |  | 72 ms |  | 93.6 MiB |  | 253.1 MiB |  | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.7 ms |  | 159 ms |  | 79.6 MiB |  | 290.3 MiB |  | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.7 ms |  | 294 ms |  | 199.8 MiB |  | 322.0 MiB |  | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 3.03 ms | +0.4 % | 23.1 ms | -2.2 % | 32.4 MiB | +0.0 % | 97.2 MiB | -1.9 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.49 ms | +0.1 % | 27.5 ms | -1.2 % | 44.2 MiB | +0.0 % | 100.8 MiB | -1.7 % | **0.93** |  |
| MixedRead | hardwoodColumnIdTags | 6.1 ms | -0.7 % | 60.8 ms | -1.8 % | 97.5 MiB | -0.4 % | 123.0 MiB | -1.8 % | **0.86** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.8 ms | +0.3 % | 55.6 ms | -1.3 % | 120.4 MiB | -0.0 % | 126.9 MiB | -3.1 % | **0.94** |  |
| MixedRead | hardwoodRowIdCity | 8.57 ms | -0.0 % | 26 ms | -1.6 % | 30.3 MiB | +0.0 % | 107.4 MiB | +1.6 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.17 ms | -0.2 % | 29 ms | -1.0 % | 30.5 MiB | -0.1 % | 100.0 MiB | -6.6 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.5 ms | -0.1 % | 79.6 ms | -1.4 % | 82.7 MiB | +0.0 % | 131.3 MiB | +6.1 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 ms | -0.7 % | 70 ms | -1.2 % | 83.1 MiB | +0.1 % | 127.5 MiB | -4.0 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 27.9 ms | -0.2 % | 202 ms | -0.1 % | 270.0 MiB | +0.0 % | 449.6 MiB | +8.8 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.4 ms | +0.0 % | 221 ms | +0.0 % | 82.8 MiB | -0.2 % | 235.1 MiB | +1.1 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 521 ms | -0.1 % | 5,585 ms | -1.3 % | 6.2 GiB | +0.1 % | 325.2 MiB | +6.0 % | 0.49 |  |
| NestedScan | hardwoodRowReaderGeneric | 103 ms | -3.7 % | 255 ms | -1.0 % | 315.5 MiB | -3.0 % | 418.9 MiB | +11.0 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 107 ms | -1.3 % | 256 ms | -0.9 % | 262.6 MiB | -3.4 % | 370.6 MiB | -5.2 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.2 % | 107 ms | -1.2 % | 130.5 MiB | -0.0 % | 112.4 MiB | +4.7 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +0.2 % | 85.2 ms | -1.3 % | 126.2 MiB | -0.0 % | 147.3 MiB | -0.2 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.1 % | 647 ms | -0.3 % | 1.1 GiB | +0.0 % | 155.0 MiB | +0.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.9 ms | +0.1 % | 1,185 ms | -0.1 % | 1.2 GiB | +0.0 % | 573.2 MiB | -52.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.0 % | 30 ms | +0.0 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.8 ms | -0.3 % | 23.3 ms | +0.0 % | 7.1 MiB | -0.3 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 180 ms | -0.5 % | 237 ms | -4.7 % | 475.9 MiB | -0.0 % | 196.8 MiB | +0.3 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 116 ms | -0.1 % | 63.3 ms | -1.7 % | 106.1 MiB | +0.2 % | 129.2 MiB | -2.1 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 124 ms | -0.4 % | 216 ms | +2.1 % | 340.3 MiB | +0.0 % | 393.5 MiB | -0.6 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | -0.2 % | 88 ms | +15.8 % | 39.8 MiB | +0.7 % | 81.4 MiB | -0.6 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -1.4 % | 21.7 ms | -0.4 % | 28.8 MiB | -0.0 % | 92.7 MiB | +1.0 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.67 ms | -0.4 % | 23 ms | -1.1 % | 24.1 MiB | -0.0 % | 100.5 MiB | +0.3 % | **0.84** |  |
| WideScan | hardwoodColumnar | 104 ms | +0.2 % | 212 ms | -1.4 % | 223.1 MiB | -0.5 % | 400.8 MiB | +15.0 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.6 ms |  | 404 ms |  | 134.9 MiB |  | 429.2 MiB |  | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms |  | 93.3 ms |  | 84.0 MiB |  | 141.0 MiB |  | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.7 ms |  | 123 ms |  | 122.2 MiB |  | 180.7 MiB |  | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodRowIdTags: cpu_ms -34.2 % from 163e440df to 5bd56abdc
- **improvement** NestedScanBenchmark.hardwoodRowReaderGeneric: cpu_ms -52.9 % from 29c1af9c1 to c37196860
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: alloc_bytes -60.6 %, cpu_ms -50.5 % from 29c1af9c1 to c37196860
