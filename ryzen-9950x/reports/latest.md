# Nightly 2026-12-02

| | |
|---|---|
| Version | 1.1.0-main26bfc12-SNAPSHOT |
| Commit | [26bfc1275](https://github.com/hardwood-hq/hardwood/commit/26bfc1275e6795f1e44e89f302e75e2149ca14b0) |
| Run | 2026-12-02T03:00:20+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 41 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | +0.5 % | 356 ms | +0.1 % | 388.4 MiB | -0.0 % | 182.9 MiB | +8.5 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 224 ms | +0.2 % | 580 ms | -0.3 % | 786.2 MiB | +0.1 % | 287.4 MiB | +0.2 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0976 ms | +0.2 % | 0.165 ms | -0.5 % | 39.3 KiB | -0.3 % | 71.8 MiB | -0.0 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.37 ms | +0.8 % | 14.8 ms | -0.8 % | 14.4 MiB | +1.2 % | 90.8 MiB | -0.3 % | 0.58 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.6 ms | -1.6 % | 37.4 ms | +0.6 % | 38.1 MiB | +0.0 % | 111.9 MiB | -1.3 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.0 % | 30.4 ms | -1.3 % | 42.0 MiB | -0.0 % | 94.8 MiB | +0.4 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.19 ms |  | 5.32 ms |  | 6.8 MiB |  | 78.8 MiB |  | 0.48 |  |
| Filter | hardwoodRowReader[matchAll] | 8.2 ms | +0.1 % | 30.7 ms | +0.6 % | 30.8 MiB | -0.0 % | 105.7 MiB | -4.9 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.26 ms | -1.3 % | 5.3 ms | -0.8 % | 6.0 MiB | -0.4 % | 76.2 MiB | -0.2 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.88 ms | +1.0 % | 14.8 ms | +2.2 % | 31.8 MiB | -0.0 % | 87.2 MiB | -0.6 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.61 ms | +0.8 % | 14.8 ms | -0.9 % | 31.9 MiB | +0.0 % | 81.1 MiB | -1.5 % | **0.96** |  |
| FlatScan | columnarDrain | 31.3 ms | -0.2 % | 331 ms | +1.7 % | 557.8 MiB | -0.0 % | 533.6 MiB | +0.7 % | 0.44 |  |
| FlatScan | hardwoodColumnar | 58.5 ms | +0.4 % | 342 ms | +0.3 % | 623.9 MiB | -0.1 % | 453.7 MiB | +1.1 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 86.8 ms | +0.2 % | 362 ms | -0.2 % | 311.9 MiB | -0.3 % | 867.6 MiB | +1.3 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.2 ms | +0.2 % | 44.9 ms | +0.0 % | 98.1 MiB | +0.0 % | 246.5 MiB | -0.5 % | 0.73 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.49 ms | +0.1 % | 72 ms | +0.1 % | 93.7 MiB | -0.0 % | 250.1 MiB | +1.4 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.5 ms | +0.3 % | 170 ms | -1.5 % | 80.2 MiB | +0.0 % | 287.9 MiB | +0.1 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 31.1 ms | +0.6 % | 296 ms | -2.5 % | 201.5 MiB | -0.4 % | 342.6 MiB | +5.5 % | 0.72 |  |
| NarrowScan | hardwoodColumnar | 28 ms | -0.3 % | 203 ms | +0.1 % | 269.9 MiB | -0.1 % | 439.1 MiB | +5.0 % | 0.43 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.1 ms | +0.1 % | 221 ms | +0.0 % | 83.0 MiB | +0.1 % | 231.3 MiB | +2.5 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 520 ms | -1.5 % | 5,520 ms | -0.3 % | 6.1 GiB | -0.0 % | 301.4 MiB | -1.1 % | 0.47 |  |
| NestedScan | hardwoodRowReaderTyped | 40.5 ms | -3.8 % | 123 ms | -2.1 % | 175.2 MiB | -4.6 % | 358.9 MiB | +3.1 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.0 % | 109 ms | +0.1 % | 130.6 MiB | -0.0 % | 112.3 MiB | +2.4 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12 ms | +0.2 % | 86.4 ms | +0.0 % | 126.3 MiB | +0.0 % | 148.2 MiB | -0.6 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 279 ms | +0.1 % | 654 ms | -0.4 % | 1.1 GiB | -0.0 % | 158.6 MiB | +3.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.6 ms | +0.0 % | 1,184 ms | +0.3 % | 1.2 GiB | +0.0 % | 564.3 MiB | -50.1 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 271 ms | +0.0 % | 30 ms | +0.0 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85 ms | -0.1 % | 23.3 ms | +3.7 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 180 ms | -0.8 % | 247 ms | +0.7 % | 476.0 MiB | +0.0 % | 205.3 MiB | +2.7 % | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms | -0.0 % | 61.1 ms | -3.5 % | 106.0 MiB | -0.0 % | 136.1 MiB | -0.3 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 122 ms | -0.4 % | 208 ms | +1.6 % | 340.1 MiB | +0.0 % | 363.0 MiB | -9.0 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms | +0.1 % | 74 ms | +0.0 % | 39.7 MiB | -0.0 % | 83.4 MiB | -0.3 % | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.41 ms | +0.3 % | 21.6 ms | +0.1 % | 28.8 MiB | +0.0 % | 90.7 MiB | +1.3 % | 0.73 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.74 ms | +0.2 % | 23.2 ms | +0.2 % | 24.3 MiB | +0.0 % | 100.7 MiB | +6.3 % | **0.84** |  |
| WideScan | hardwoodColumnar | 100 ms | -1.8 % | 205 ms | -2.2 % | 227.4 MiB | +0.1 % | 289.4 MiB | -1.1 % | 0.75 |  |
| Write | hardwoodColumnar[ZSTD] | 20.6 ms | +0.3 % | 94.7 ms | -0.2 % | 83.8 MiB | -0.0 % | 141.0 MiB | -2.0 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 55.5 ms | -0.2 % | 123 ms | -0.5 % | 122.2 MiB | +0.0 % | 171.2 MiB | +6.2 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
