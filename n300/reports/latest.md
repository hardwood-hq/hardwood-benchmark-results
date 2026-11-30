# Nightly 2026-11-30

| | |
|---|---|
| Version | 1.1.0-main58e1b53-SNAPSHOT |
| Commit | [58e1b53ad](https://github.com/hardwood-hq/hardwood/commit/58e1b53add35113e951c8bb3303ae4891a1c3cd1) |
| Run | 2026-11-30T10:13:47+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 66 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 219 ms | -2.3 % | 1,634 ms | -2.0 % | 369.6 MiB | -0.1 % | 168.7 MiB | -2.0 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 1,002 ms | +0.4 % | 2,520 ms | -0.8 % | 769.6 MiB | +0.3 % | 286.2 MiB | -2.8 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.409 ms | +2.0 % | 0.641 ms | +0.4 % | 40.7 KiB | +0.3 % | 71.7 MiB | +0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.5 % | 52.8 ms | +1.0 % | 11.7 MiB | +0.6 % | 84.3 MiB | +4.8 % | 0.44 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.8 ms | +0.2 % | 144 ms | -2.0 % | 32.8 MiB | +0.7 % | 111.3 MiB | +7.8 % | 0.28 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | -1.4 % | 89.8 ms | -0.4 % | 40.7 MiB | -0.0 % | 91.7 MiB | +9.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 5.32 ms | -0.3 % | 20.3 ms | -0.7 % | 6.0 MiB | -0.0 % | 72.8 MiB | -5.5 % | 0.50 |  |
| Filter | hardwoodRowReader[matchAll] | 38.7 ms | -0.4 % | 104 ms | -0.5 % | 29.6 MiB | -0.0 % | 75.7 MiB | -1.7 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 5.99 ms | -1.9 % | 19.8 ms | -0.9 % | 5.4 MiB | +0.1 % | 75.2 MiB | -0.0 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.3 ms | -1.8 % | 50.2 ms | -2.5 % | 31.8 MiB | +0.0 % | 93.1 MiB | +23.9 % | **0.90** |  |
| FixedSizeListScan | rowFast[768] | 19.5 ms |  | 54.6 ms |  | 31.9 MiB |  | 91.1 MiB |  | **0.95** |  |
| FlatScan | columnarDrain | 149 ms | +1.1 % | 923 ms | -0.2 % | 542.5 MiB | +0.1 % | 486.8 MiB | +6.1 % | 0.39 |  |
| FlatScan | hardwoodColumnar | 275 ms | +0.2 % | 1,085 ms | -0.2 % | 609.3 MiB | -0.0 % | 501.8 MiB | +27.7 % | **0.85** |  |
| FlatScan | hardwoodRowReaderIndexed | 434 ms | +0.3 % | 1,167 ms | +0.3 % | 295.9 MiB | +0.2 % | 1.7 GiB | +20.7 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.4 ms | -0.3 % | 146 ms | +1.0 % | 97.4 MiB | -0.0 % | 183.4 MiB | -1.9 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 ms | -22.6 % | 282 ms | -27.2 % | 99.3 MiB | +0.0 % | 227.0 MiB | +8.6 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 108 ms | -1.3 % | 649 ms | -1.8 % | 74.5 MiB | +0.0 % | 216.7 MiB | -2.1 % | 0.76 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 199 ms | -2.1 % | 1,263 ms | -1.3 % | 170.7 MiB | +0.0 % | 247.0 MiB | -2.0 % | **0.80** |  |
| NarrowScan | hardwoodColumnar | 90.3 ms | -3.5 % | 536 ms | -0.5 % | 268.5 MiB | -0.1 % | 157.8 MiB | -5.9 % | 0.66 |  |
| NarrowScan | hardwoodRowReaderIndexed | 173 ms | +1.9 % | 568 ms | -0.6 % | 80.5 MiB | -0.1 % | 263.6 MiB | -5.6 % | **0.88** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,830 ms | +0.3 % | 20,070 ms | +0.1 % | 6.0 GiB | -0.1 % | 226.6 MiB | +1.5 % | 0.29 |  |
| NestedScan | hardwoodRowReaderTyped | 164 ms |  | 406 ms |  | 180.9 MiB |  | 754.1 MiB |  | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 88.2 ms |  | 661 ms |  | 126.8 MiB |  | 85.6 MiB |  | 0.40 |  |
| NullableScan | hardwoodColumns[50] | 90.3 ms |  | 672 ms |  | 123.8 MiB |  | 83.3 MiB |  | 0.38 |  |
| OneBrc | hardwoodColumnIds | 1,313 ms | -0.0 % | 2,500 ms | -0.8 % | 1.1 GiB | -0.0 % | 144.1 MiB | +0.3 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 499 ms | +0.2 % | 3,615 ms | -0.3 % | 1.1 GiB | -0.0 % | 2.1 GiB | +224.3 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 308 ms | +0.3 % | 128 ms | -7.3 % | 21.6 MiB | -0.1 % | 73.1 MiB | +0.0 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 110 ms | -2.2 % | 55 ms | -2.9 % | 7.2 MiB | -0.0 % | 73.4 MiB | -1.1 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 485 ms | -1.7 % | 1,113 ms | +1.2 % | 468.7 MiB | +0.1 % | 200.0 MiB | +6.6 % | 0.24 |  |
| S3Scan | hardwoodProjectedScan | 176 ms | +0.6 % | 257 ms | -7.8 % | 105.7 MiB | +0.0 % | 131.1 MiB | -10.7 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 246 ms | -0.1 % | 678 ms | -5.5 % | 316.1 MiB | -14.7 % | 345.8 MiB | -4.6 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 308 ms | -1.2 % | 348 ms | -4.1 % | 39.8 MiB | +0.0 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.6 ms | +0.2 % | 73.6 ms | +0.5 % | 27.6 MiB | +0.0 % | 82.3 MiB | -0.7 % | 0.66 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | -1.5 % | 87.3 ms | -1.5 % | 22.0 MiB | -0.3 % | 79.6 MiB | -11.9 % | **0.83** |  |
| WideScan | hardwoodColumnar | 352 ms | -4.9 % | 590 ms | -24.4 % | 232.5 MiB | -0.1 % | 426.1 MiB | +7.0 % | 0.77 |  |
| Write | hardwoodColumnar[ZSTD] | 103 ms | +0.2 % | 410 ms | +0.0 % | 81.5 MiB | +0.0 % | 137.7 MiB | -2.1 % | 0.73 |  |
| Write | hardwoodRow[ZSTD] | 268 ms | -0.8 % | 598 ms | +1.3 % | 119.6 MiB | -0.0 % |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
