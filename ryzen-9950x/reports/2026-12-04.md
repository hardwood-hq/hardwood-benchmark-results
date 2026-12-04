# Nightly 2026-12-04

| | |
|---|---|
| Version | 1.1.0-mainc44bfa9-SNAPSHOT |
| Commit | [c44bfa9db](https://github.com/hardwood-hq/hardwood/commit/c44bfa9dbb3c7fc59dbc725776c12a3a2a343275) |
| Run | 2026-12-04T03:00:52+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 41 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | -0.0 % | 357 ms | +0.1 % | 388.6 MiB | +0.1 % | 190.7 MiB | +4.2 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 222 ms | -1.0 % | 572 ms | -1.4 % | 786.0 MiB | -0.0 % | 285.6 MiB | -0.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0996 ms | +2.1 % | 0.167 ms | +0.6 % | 39.2 KiB | -0.5 % | 72.1 MiB | +0.4 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.36 ms | -0.4 % | 14.7 ms | -0.6 % | 14.4 MiB | -0.4 % | 90.2 MiB | -0.7 % | 0.58 |  |
| DictionaryFilter | hardwoodRowLtWide | 11 ms | +1.6 % | 37.8 ms | +1.2 % | 38.1 MiB | -0.1 % | 116.5 MiB | +3.9 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.89 ms | +0.5 % | 30.6 ms | -0.8 % | 42.0 MiB | +0.0 % | 96.1 MiB | +1.8 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | -13.0 % | 5.11 ms | -3.8 % | 6.8 MiB | -0.6 % | 77.7 MiB | -0.9 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.2 ms | +0.2 % | 30.8 ms | +0.3 % | 30.8 MiB | -0.0 % | 118.8 MiB | +6.9 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.32 ms | +3.7 % | 5.38 ms | +1.5 % | 6.1 MiB | +1.7 % | 76.8 MiB | +0.8 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 2.83 ms | -1.7 % | 14.7 ms | -0.1 % | 31.8 MiB | -0.0 % | 92.8 MiB | +5.8 % | **0.93** |  |
| FixedSizeListScan | rowFast[768] | 4.54 ms | -0.8 % | 15 ms | +0.3 % | 31.9 MiB | -0.0 % | 86.7 MiB | +5.4 % | **0.96** |  |
| FlatScan | columnarDrain | 31.3 ms | -0.1 % | 326 ms | -1.6 % | 557.8 MiB | +0.0 % | 532.8 MiB | +0.5 % | 0.45 |  |
| FlatScan | hardwoodColumnar | 58.8 ms | +0.7 % | 340 ms | -0.3 % | 624.2 MiB | +0.0 % | 439.7 MiB | -2.0 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 87.6 ms | +0.9 % | 373 ms | +2.8 % | 312.9 MiB | +0.1 % | 1.6 GiB | +93.2 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.17 ms | -0.1 % | 44.5 ms | -1.0 % | 98.1 MiB | -0.0 % | 242.5 MiB | -2.1 % | 0.74 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 ms | +0.3 % | 71.8 ms | -0.1 % | 93.7 MiB | +0.0 % | 250.1 MiB | +0.8 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 ms | -5.9 % | 163 ms | -4.3 % | 79.8 MiB | -0.4 % | 292.7 MiB | +1.8 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 29.7 ms | -3.8 % | 293 ms | -1.3 % | 200.3 MiB | -0.6 % | 331.2 MiB | -0.4 % | 0.74 |  |
| NarrowScan | hardwoodColumnar | 28 ms | -0.1 % | 203 ms | +0.1 % | 270.0 MiB | +0.0 % | 437.0 MiB | +4.5 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.3 ms | +0.6 % | 221 ms | +0.0 % | 83.1 MiB | +0.1 % | 234.4 MiB | +1.4 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 525 ms | +0.7 % | 5,625 ms | +1.9 % | 6.1 GiB | -0.0 % | 313.6 MiB | +2.9 % | 0.45 |  |
| NestedScan | hardwoodRowReaderTyped | 41.5 ms | +2.4 % | 120 ms | -2.6 % | 174.2 MiB | -0.6 % | 313.7 MiB | -12.4 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | +0.2 % | 108 ms | -0.3 % | 130.6 MiB | +0.0 % | 120.4 MiB | +7.5 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +1.0 % | 86 ms | -0.4 % | 126.3 MiB | +0.0 % | 144.8 MiB | -2.8 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 279 ms | -0.1 % | 653 ms | -0.1 % | 1.1 GiB | -0.0 % | 153.3 MiB | -0.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.5 ms | -0.1 % | 1,184 ms | -0.0 % | 1.2 GiB | -0.0 % | 1.2 GiB | +109.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms | -0.1 % | 32.5 ms | +8.3 % | 21.7 MiB | +0.4 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 84.9 ms | -0.1 % | 24.2 ms | +7.4 % | 7.1 MiB | +0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 182 ms | +1.2 % | 245 ms | +0.0 % | 475.8 MiB | -0.0 % | 205.2 MiB | +2.7 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms | -0.2 % | 64.4 ms | +3.6 % | 105.9 MiB | -0.2 % | 140.6 MiB | +3.0 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 ms | +0.6 % | 209 ms | +0.5 % | 340.1 MiB | +0.0 % | 403.5 MiB | +11.2 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | +0.0 % | 78 ms | +5.4 % | 39.4 MiB | -0.9 % | 83.1 MiB | -0.3 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.3 ms | -3.1 % | 21.9 ms | +1.2 % | 28.8 MiB | -0.1 % | 91.1 MiB | +0.5 % | 0.71 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.67 ms | -1.2 % | 23.4 ms | +0.8 % | 24.2 MiB | -0.4 % | 101.5 MiB | +7.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 101 ms | +0.1 % | 205 ms | -1.0 % | 232.8 MiB | +2.3 % | 291.2 MiB | +0.6 % | 0.75 |  |
| Write | hardwoodColumnar[ZSTD] | 20.4 ms | -0.4 % | 94.4 ms | -0.3 % | 83.8 MiB | -0.0 % | 141.3 MiB | -1.1 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.6 ms | +0.1 % | 123 ms | +0.0 % | 122.1 MiB | -0.0 % | 160.3 MiB | -4.4 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FloatEncodingBenchmark.hardwoodRead[ZSTD][BYTE_STREAM_SPLIT]: cpu_ms -37.7 % from c37196860 to 0aa844047
- **improvement** NestedColumnScanBenchmark.hardwoodColumnReaders: alloc_bytes -73.1 %, cpu_ms -71.0 % from 29c1af9c1 to c37196860
- **improvement** TimeWindowBenchmark.hardwoodColumnFiltered[last25pct]: alloc_bytes -63.9 % from 29c1af9c1 to c37196860
