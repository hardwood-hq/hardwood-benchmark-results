# Nightly 2026-12-27

| | |
|---|---|
| Version | 1.2.0-main02f634a-SNAPSHOT |
| Commit | [02f634a23](https://github.com/hardwood-hq/hardwood/commit/02f634a235a9f6d71018fac84c067b51e80ae5a8) |
| Run | 2026-12-27T03:02:02+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 219 ms | +0.5 % | 1,630 ms | +0.5 % | 369.8 MiB | +0.0 % | 170.8 MiB | -2.6 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,007 ms | +0.7 % | 2,500 ms | +0.0 % | 769.6 MiB | +0.2 % | 287.8 MiB | -1.2 % | **0.95** |  |
| BloomFilter | hardwoodBloom[absent] | 0.426 ms | +6.8 % | 0.642 ms | +2.5 % | 39.7 KiB | +0.4 % | 71.4 MiB | -0.2 % | 0.63 |  |
| DictionaryFilter | hardwoodRowIn | 9.94 ms | -1.8 % | 52 ms | -0.7 % | 11.5 MiB | -0.1 % | 79.6 MiB | +2.0 % | 0.41 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.1 ms | -2.0 % | 142 ms | +0.8 % | 32.7 MiB | -0.0 % | 95.6 MiB | -3.5 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.6 ms | +0.8 % | 90 ms | +3.2 % | 40.7 MiB | +0.0 % | 85.2 MiB | +0.6 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.87 ms | +3.6 % | 20.5 ms | -2.7 % | 6.0 MiB | -0.2 % | 75.9 MiB | -1.2 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.3 ms | +0.5 % | 100 ms | +0.7 % | 29.6 MiB | +0.0 % | 77.6 MiB | -0.9 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.14 ms | +1.4 % | 20 ms | -0.9 % | 5.4 MiB | +0.1 % | 76.4 MiB | +2.6 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.8 ms | +1.6 % | 52 ms | +0.5 % | 31.8 MiB | +0.0 % | 89.6 MiB | +20.1 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.9 ms | +0.6 % | 57 ms | +0.9 % | 31.9 MiB | +0.0 % | 78.9 MiB | -13.5 % | **0.94** |  |
| FlatScan | columnarDrain | 132 ms | -0.6 % | 880 ms | +1.1 % | 541.8 MiB | +0.1 % | 416.0 MiB | -3.1 % | 0.27 |  |
| FlatScan | hardwoodColumnar | 257 ms | +1.1 % | 1,075 ms | +2.6 % | 609.3 MiB | +0.0 % | 392.2 MiB | -4.2 % | **0.86** |  |
| FlatScan | hardwoodRowReaderIndexed | 396 ms | +3.9 % | 1,110 ms | +1.5 % | 291.1 MiB | -0.2 % | 1.6 GiB | +78.5 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.6 ms | +2.0 % | 139 ms | +1.7 % | 95.9 MiB | -0.0 % | 185.7 MiB | -2.3 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | -0.2 % | 278 ms | +0.0 % | 99.3 MiB | +0.0 % | 216.4 MiB | +0.4 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 ms | -0.6 % | 608 ms | +0.0 % | 75.6 MiB | +1.7 % |  |  | 0.80 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 185 ms | -2.7 % | 1,192 ms | -0.1 % | 178.9 MiB | +4.6 % | 256.0 MiB | +1.3 % | 0.74 |  |
| MixedRead | hardwoodColumnIdCity | 12.3 ms | +0.1 % | 63 ms | +0.8 % | 32.4 MiB | +0.0 % | 87.0 MiB | +0.5 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | +0.2 % | 76.2 ms | +0.9 % | 35.1 MiB | -0.3 % | 98.1 MiB | -1.5 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.9 ms | +0.8 % | 169 ms | +1.2 % | 101.7 MiB | +0.4 % | 109.0 MiB | -2.1 % | 0.72 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.5 ms | -0.5 % | 177 ms | +1.3 % | 112.8 MiB | +0.1 % | 124.3 MiB | -0.4 % | **0.92** |  |
| MixedRead | hardwoodRowIdCity | 41.4 ms | -0.4 % | 90 ms | -1.3 % | 29.8 MiB | +0.1 % | 93.4 MiB | -2.6 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 37 ms | +1.3 % | 97.1 ms | +1.9 % | 29.4 MiB | +0.0 % | 100.9 MiB | +3.3 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -0.1 % | 231 ms | -0.5 % | 82.4 MiB | -0.4 % | 129.4 MiB | +20.9 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.4 ms | -0.2 % | 198 ms | -2.2 % | 81.7 MiB | -1.2 % | 110.0 MiB | -10.9 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 94.9 ms | -0.1 % | 545 ms | +1.2 % | 268.3 MiB | -0.0 % | 179.7 MiB | +9.8 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 172 ms | +1.3 % | 580 ms | +0.3 % | 80.7 MiB | +0.4 % | 211.6 MiB | -10.0 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,528 ms | +1.5 % | 18,780 ms | +1.5 % | 6.2 GiB | +0.1 % | 231.3 MiB | -0.2 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 372 ms | -0.5 % | 857 ms | +2.0 % | 308.5 MiB | +0.1 % | 701.1 MiB | -12.4 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 336 ms | +0.7 % | 813 ms | +3.3 % | 255.6 MiB | +0.0 % | 574.1 MiB | -10.6 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 49.3 ms | +1.6 % | 335 ms | +0.9 % | 126.9 MiB | +0.1 % | 86.4 MiB | -1.5 % | **0.82** |  |
| NullableScan | hardwoodColumns[50] | 45 ms | -0.0 % | 247 ms | +0.4 % | 123.8 MiB | +0.0 % | 121.8 MiB | -0.1 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,308 ms | -0.6 % | 2,515 ms | -0.7 % | 1.1 GiB | -0.0 % | 145.8 MiB | +0.6 % | **0.98** |  |
| OneBrc | hardwoodColumnSplits | 491 ms | -0.1 % | 3,581 ms | +0.0 % | 1.1 GiB | -0.0 % | 793.8 MiB | +5.1 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 286 ms | -0.0 % | 105 ms | -14.3 % | 21.6 MiB | -0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.8 ms | +0.0 % | 59.1 ms | +0.8 % | 7.1 MiB | +0.1 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 367 ms | +0.3 % | 1,103 ms | -1.9 % | 467.2 MiB | +0.1 % | 176.5 MiB | -0.7 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 155 ms | +0.3 % | 251 ms | +0.0 % | 104.7 MiB | +0.2 % | 145.6 MiB | +2.3 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 190 ms | -1.6 % | 715 ms | +1.7 % | 370.6 MiB | -0.1 % | 285.0 MiB | -16.3 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 272 ms | +0.5 % | 430 ms | +19.4 % | 39.7 MiB | -0.1 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 126 ms | +0.6 % | 956 ms | +0.7 % | 27.1 MiB | -0.3 % | 115.0 MiB | +2.8 % | 0.14 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 ms | +1.2 % | 72.5 ms | +0.4 % | 26.3 MiB | -0.1 % | 83.6 MiB | -5.0 % | 0.61 | not settled |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.9 ms | +2.0 % | 89.2 ms | +2.8 % | 21.9 MiB | +0.0 % | 95.0 MiB | +7.5 % | **0.83** |  |
| WideScan | hardwoodColumnar | 365 ms | +1.8 % | 610 ms | +3.4 % | 225.1 MiB | -0.1 % | 464.1 MiB | -14.0 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 250 ms | -4.2 % | 1,170 ms | -0.8 % | 133.2 MiB | +0.8 % | 419.6 MiB | -0.4 % | 0.61 |  |
| Write | hardwoodColumnar[ZSTD] | 94.7 ms | -1.4 % | 404 ms | +1.4 % | 80.1 MiB | +0.2 % | 140.8 MiB | +1.0 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 224 ms | -2.9 % | 490 ms | -2.8 % | 118.5 MiB | +0.2 % | 142.0 MiB | -6.7 % | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** BloomFilterBenchmark.hardwoodBloom[absent]: wall_ms +6.4 % from 8963629ad to 02f634a23; side by side wall_ms -0.4 %
- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: wall_ms -4.0 % from ed34e989f to 8963629ad
- **improvement** WriteBenchmark.hardwoodRow[ZSTD]: wall_ms -3.2 % from ed34e989f to 8963629ad
