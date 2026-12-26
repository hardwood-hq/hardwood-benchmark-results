# Nightly 2026-12-26

| | |
|---|---|
| Version | 1.2.0-main8963629-SNAPSHOT |
| Commit | [8963629ad](https://github.com/hardwood-hq/hardwood/commit/8963629ad9220c29c7cfe277f9d402288a60e39b) |
| Run | 2026-12-26T03:02:01+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | -0.2 % | 1,620 ms | -0.2 % | 369.3 MiB | -0.1 % | 178.9 MiB | +2.7 % | 0.55 |  |
| BinaryScan | hardwoodRowStrings | 1,002 ms | +0.2 % | 2,540 ms | +1.6 % | 766.8 MiB | -0.2 % | 290.4 MiB | -0.3 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.403 ms | +1.0 % | 0.629 ms | +0.3 % | 39.5 KiB | +0.5 % | 71.6 MiB | +0.1 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.1 % | 52.3 ms | -0.9 % | 11.5 MiB | -0.1 % | 78.1 MiB | -0.0 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.9 ms | -0.0 % | 143 ms | +2.7 % | 32.5 MiB | -1.8 % | 99.1 MiB | -2.5 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.6 ms | +0.9 % | 88.8 ms | +2.1 % | 40.7 MiB | +0.0 % | 83.6 MiB | -1.3 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.88 ms | +3.7 % | 21.1 ms | -0.2 % | 5.9 MiB | -0.4 % | 76.0 MiB | -1.1 % | 0.35 |  |
| Filter | hardwoodRowReader[matchAll] | 37.3 ms | +0.4 % | 101 ms | +1.8 % | 29.6 MiB | +0.0 % | 77.6 MiB | -0.9 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.06 ms | -0.0 % | 20 ms | -0.9 % | 5.4 MiB | +0.1 % | 74.4 MiB | +0.3 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.8 ms | +2.1 % | 53.7 ms | +3.7 % | 31.8 MiB | +0.0 % | 74.6 MiB | +0.2 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.9 ms | +0.8 % | 57.4 ms | +1.6 % | 31.9 MiB | +0.0 % | 91.1 MiB | +0.5 % | **0.94** |  |
| FlatScan | columnarDrain | 136 ms | +3.7 % | 904 ms | +4.0 % | 541.5 MiB | +0.0 % | 402.1 MiB | -6.7 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 254 ms | -0.2 % | 1,050 ms | +0.5 % | 608.2 MiB | -0.2 % | 387.6 MiB | -5.3 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 395 ms | +3.7 % | 1,140 ms | +4.3 % | 291.2 MiB | -0.1 % | 1.6 GiB | +70.1 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.5 ms | +1.9 % | 136 ms | +0.0 % | 95.9 MiB | -0.0 % | 190.0 MiB | +0.8 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 ms | +0.1 % | 278 ms | -0.4 % | 99.3 MiB | +0.0 % | 212.2 MiB | -3.3 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99 ms | +0.1 % | 608 ms | +0.0 % | 75.6 MiB | +1.8 % | 213.5 MiB | -4.0 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 186 ms | -4.3 % | 1,193 ms | -2.7 % | 179.1 MiB | +4.8 % | 260.4 MiB | +3.5 % | 0.75 |  |
| MixedRead | hardwoodColumnIdCity | 12.3 ms | +0.8 % | 63.3 ms | +1.6 % | 32.4 MiB | +0.0 % | 86.5 MiB | +0.6 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | -1.5 % | 75.6 ms | -1.2 % | 35.2 MiB | -11.4 % | 102.6 MiB | +4.0 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.6 ms | -1.2 % | 166 ms | -0.7 % | 100.9 MiB | -0.3 % | 116.3 MiB | +6.9 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.9 ms | +0.2 % | 176 ms | +2.8 % | 112.1 MiB | -7.0 % | 127.7 MiB | +8.3 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41.5 ms | +4.1 % | 92 ms | +1.8 % | 29.8 MiB | +0.4 % | 95.9 MiB | -3.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.9 ms | +1.3 % | 97.4 ms | +2.2 % | 29.4 MiB | -0.1 % | 101.0 MiB | +3.5 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -1.7 % | 231 ms | -0.5 % | 83.9 MiB | +1.5 % | 107.0 MiB | -0.1 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 ms | -0.4 % | 196 ms | -3.1 % | 82.1 MiB | -0.8 % | 123.5 MiB | +4.0 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 95.8 ms | +3.3 % | 546 ms | +1.5 % | 268.6 MiB | +0.1 % | 142.1 MiB | -20.9 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 174 ms | +2.5 % | 578 ms | +0.3 % | 80.7 MiB | +0.4 % | 220.6 MiB | -6.4 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,509 ms | +0.8 % | 18,720 ms | +1.2 % | 6.2 GiB | +0.0 % | 224.0 MiB | -6.5 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 374 ms | -0.1 % | 870 ms | +3.6 % | 308.5 MiB | +0.1 % | 677.1 MiB | -15.7 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 334 ms | -14.6 % | 787 ms | -8.9 % | 255.6 MiB | +0.1 % | 383.8 MiB | -42.8 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.7 ms | +0.7 % | 334 ms | +0.6 % | 126.8 MiB | +0.0 % | 90.5 MiB | +4.2 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45.1 ms | +0.4 % | 247 ms | +0.5 % | 123.8 MiB | +0.0 % | 117.9 MiB | -4.6 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,309 ms | -0.6 % | 2,540 ms | +0.3 % | 1.1 GiB | +0.0 % | 145.2 MiB | +0.2 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 491 ms | -0.6 % | 3,571 ms | -0.3 % | 1.1 GiB | +0.0 % | 819.3 MiB | +8.5 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 287 ms | +0.1 % | 112 ms | -15.1 % | 21.6 MiB | -0.3 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.6 ms | -0.2 % | 63.6 ms | +18.6 % | 7.1 MiB | +0.3 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 365 ms | -0.5 % | 1,110 ms | -2.6 % | 466.4 MiB | -0.2 % | 165.1 MiB | -13.1 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 154 ms | -0.2 % | 251 ms | +0.0 % | 104.6 MiB | +0.2 % | 148.6 MiB | +9.2 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 196 ms | +1.7 % | 713 ms | +1.4 % | 370.6 MiB | -0.0 % | 427.5 MiB | +25.5 % | 0.14 | not settled |
| S3Scan | hardwoodWideFilteredScan | 273 ms | +1.5 % | 345 ms | -8.0 % | 39.7 MiB | -0.2 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 125 ms | +1.4 % | 952 ms | +1.3 % | 26.9 MiB | -1.6 % |  |  | 0.14 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 ms | +0.8 % | 73.5 ms | +1.8 % | 26.3 MiB | -4.6 % | 88.0 MiB | +4.9 % | 0.62 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.1 ms | +3.0 % | 87.6 ms | +1.0 % | 21.8 MiB | -0.2 % | 91.6 MiB | +4.7 % | **0.82** |  |
| WideScan | hardwoodColumnar | 361 ms | +1.4 % | 603 ms | +2.8 % | 226.1 MiB | +1.1 % | 453.1 MiB | -16.0 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 252 ms | -3.5 % | 1,180 ms | -0.4 % | 133.1 MiB | +0.7 % | 427.1 MiB | +2.0 % | 0.62 |  |
| Write | hardwoodColumnar[ZSTD] | 95 ms | -1.1 % | 410 ms | +3.0 % | 80.2 MiB | +0.3 % | 135.2 MiB | -3.0 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 224 ms | -3.3 % | 486 ms | -3.6 % | 118.5 MiB | +0.3 % | 151.6 MiB | -5.2 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: alloc_bytes +1.8 % from ed34e989f to 8963629ad; side by side alloc_bytes +1.7 %
- **regression** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: alloc_bytes +4.8 % from ed34e989f to 8963629ad; side by side alloc_bytes +4.6 %
