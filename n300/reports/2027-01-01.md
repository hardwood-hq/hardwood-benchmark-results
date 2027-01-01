# Nightly 2027-01-01

| | |
|---|---|
| Version | 1.2.0-main67754ea-SNAPSHOT |
| Commit | [67754ea75](https://github.com/hardwood-hq/hardwood/commit/67754ea756e35981fe77729197090646b2d2d755) |
| Run | 2027-01-01T03:01:23+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 220 ms | +0.5 % | 1,640 ms | +0.5 % | 369.9 MiB | +0.0 % | 190.1 MiB | +15.9 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 1,012 ms | +1.5 % | 2,530 ms | +1.2 % | 766.9 MiB | -0.1 % | 265.8 MiB | -8.5 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.4 ms | -0.5 % | 0.625 ms | -1.5 % | 38.6 KiB | -2.6 % | 71.4 MiB | -0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10 ms | -0.5 % | 52.3 ms | -0.0 % | 11.5 MiB | -0.7 % | 82.9 MiB | +6.6 % | 0.39 |  |
| DictionaryFilter | hardwoodRowLtWide | 41.9 ms | -0.5 % | 142 ms | +0.0 % | 32.6 MiB | -0.6 % | 99.6 MiB | +3.6 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -0.6 % | 87.8 ms | -1.3 % | 40.7 MiB | -0.0 % | 89.4 MiB | +5.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.65 ms | -2.8 % | 20.7 ms | -1.0 % | 6.0 MiB | +0.1 % | 77.4 MiB | +1.0 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.7 ms | +1.0 % | 104 ms | +4.1 % | 28.1 MiB | -5.1 % | 73.6 MiB | -5.2 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 5.66 ms | -7.1 % | 20 ms | +0.3 % | 5.3 MiB | -0.1 % | 77.8 MiB | +5.5 % | 0.52 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | -1.0 % | 51.4 ms | -1.3 % | 31.8 MiB | -0.0 % | 75.1 MiB | -0.4 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -1.2 % | 55.3 ms | -2.8 % | 31.9 MiB | +0.0 % | 90.1 MiB | -0.5 % | **0.95** |  |
| FlatScan | columnarDrain | 131 ms | -1.5 % | 858 ms | -2.6 % | 541.0 MiB | -0.0 % | 407.7 MiB | -2.1 % | 0.24 |  |
| FlatScan | hardwoodColumnar | 252 ms | -1.0 % | 1,050 ms | -0.5 % | 608.3 MiB | -0.1 % | 385.2 MiB | -1.8 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 372 ms | -3.2 % | 1,093 ms | -0.9 % | 287.9 MiB | -1.0 % | 530.7 MiB | -38.3 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.5 ms | -1.5 % | 135 ms | -1.1 % | 95.9 MiB | +0.0 % | 187.1 MiB | +1.0 % | 0.56 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 ms | -1.3 % | 275 ms | -1.3 % | 99.3 MiB | -0.0 % | 218.7 MiB | -1.0 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 97.8 ms | -0.2 % | 601 ms | -0.9 % | 62.2 MiB | -17.6 % | 224.8 MiB | +2.0 % | 0.80 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 177 ms | -3.6 % | 1,148 ms | -3.4 % | 75.8 MiB | -57.6 % | 241.5 MiB | -4.6 % | 0.74 |  |
| MixedRead | hardwoodColumnIdCity | 12.2 ms | -0.8 % | 62 ms | -0.4 % | 32.4 MiB | -0.0 % | 87.4 MiB | +0.3 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | +0.3 % | 74.2 ms | -0.9 % | 35.2 MiB | +0.4 % | 99.2 MiB | +1.0 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.9 ms | +0.1 % | 169 ms | +0.0 % | 101.9 MiB | -0.1 % | 115.2 MiB | +5.7 % | 0.69 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.2 ms | +1.1 % | 170 ms | -0.3 % | 112.1 MiB | -0.2 % | 122.1 MiB | +0.9 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41 ms | -1.0 % | 91.6 ms | +0.4 % | 29.8 MiB | +0.1 % | 85.9 MiB | -5.8 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | -1.6 % | 95.7 ms | -1.5 % | 29.4 MiB | -0.1 % | 89.6 MiB | -8.0 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -0.1 % | 231 ms | -0.5 % | 83.4 MiB | +1.1 % | 114.3 MiB | +5.6 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.1 ms | -0.3 % | 199 ms | +0.0 % | 83.1 MiB | +0.6 % | 122.1 MiB | +2.7 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 91.8 ms | -3.0 % | 538 ms | -0.7 % | 268.5 MiB | -0.1 % | 199.2 MiB | +21.7 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 161 ms | -6.2 % | 573 ms | -1.0 % | 80.3 MiB | -0.4 % |  |  | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,463 ms | -1.8 % | 18.3 s | -2.0 % | 6.1 GiB | -1.1 % | 204.6 MiB | -9.3 % | 0.30 |  |
| NestedScan | hardwoodRowReaderGeneric | 369 ms | -0.9 % | 817 ms | -2.8 % | 287.8 MiB | -6.6 % | 667.7 MiB | -7.5 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 330 ms | -1.1 % | 765 ms | -1.9 % | 234.3 MiB | -8.2 % | 502.1 MiB | -11.1 % | **0.97** | bimodal |
| NullableScan | hardwoodColumns[10] | 48.4 ms | -0.8 % | 333 ms | -0.6 % | 126.7 MiB | -0.1 % | 85.9 MiB | -1.9 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 44.5 ms | -0.9 % | 246 ms | -0.4 % | 123.7 MiB | -0.1 % | 121.8 MiB | -0.2 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,308 ms | +0.0 % | 2,535 ms | +0.8 % | 1.1 GiB | -0.0 % | 147.0 MiB | +2.6 % | **0.99** | not settled |
| OneBrc | hardwoodColumnSplits | 492 ms | +0.1 % | 3,565 ms | +0.0 % | 1.1 GiB | -0.0 % | 664.1 MiB | -17.4 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 286 ms | -0.1 % | 115 ms | -20.7 % | 21.6 MiB | +0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.2 ms | -0.5 % | 76.4 ms | +18.3 % | 7.1 MiB | +0.1 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 362 ms | -0.8 % | 1,017 ms | -4.1 % | 466.1 MiB | -0.1 % | 160.4 MiB | -11.4 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 152 ms | -1.4 % | 251 ms | -1.1 % | 104.4 MiB | -0.3 % | 154.6 MiB | +6.2 % | 0.17 | not settled |
| S3Scan | hardwoodRemoteBesideWideRemote | 194 ms | +0.4 % | 715 ms | +1.4 % | 370.3 MiB | -0.0 % | 355.3 MiB | +9.0 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 272 ms | -0.2 % | 365 ms | +4.3 % | 39.7 MiB | -0.0 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 125 ms | +2.0 % | 950 ms | +1.8 % | 27.5 MiB | +0.5 % | 97.5 MiB | -11.1 % | 0.13 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | -1.4 % | 72.1 ms | -1.3 % | 26.4 MiB | +0.2 % | 84.1 MiB | -4.7 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 26.9 ms | -3.4 % | 85 ms | -3.8 % | 21.9 MiB | +0.0 % | 80.9 MiB | -10.3 % | **0.82** |  |
| WideScan | hardwoodColumnar | 185 ms | -48.9 % | 468 ms | -23.2 % | 190.0 MiB | -15.5 % | 322.1 MiB | -30.6 % | 0.57 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 250 ms | -0.8 % | 1,182 ms | +0.6 % | 106.4 MiB | -20.1 % | 437.2 MiB | +4.6 % | 0.61 |  |
| Write | hardwoodColumnar[ZSTD] | 93.8 ms | -1.0 % | 395 ms | -0.2 % | 64.4 MiB | -19.5 % | 139.7 MiB | -0.7 % | 0.73 |  |
| Write | hardwoodRow[ZSTD] | 223 ms | -0.6 % | 486 ms | -0.4 % | 102.8 MiB | -13.2 % | 260.1 MiB | +78.3 % | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: alloc_bytes -19.5 % from c56e692d6 to 67754ea75
