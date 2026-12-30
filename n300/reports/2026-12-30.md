# Nightly 2026-12-30

| | |
|---|---|
| Version | 1.2.0-mainaf466e6-SNAPSHOT |
| Commit | [af466e648](https://github.com/hardwood-hq/hardwood/commit/af466e648635e7914787ecadcdb1d03d4ae517f9) |
| Run | 2026-12-30T18:03:29+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 219 ms | +0.2 % | 1,634 ms | +0.6 % | 369.9 MiB | +0.0 % | 147.9 MiB | -13.4 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 996 ms | -0.1 % | 2,500 ms | +0.0 % | 767.5 MiB | -0.0 % | 290.4 MiB | +0.9 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.4 ms | -0.7 % | 0.63 ms | -0.6 % | 38.4 KiB | -3.2 % | 71.7 MiB | +0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.6 % | 52.3 ms | -0.0 % | 11.5 MiB | +0.0 % | 77.6 MiB | -0.7 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 41.8 ms | -1.6 % | 131 ms | -8.2 % | 32.5 MiB | -0.8 % | 101.1 MiB | +2.0 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | -0.3 % | 88.4 ms | -0.6 % | 40.7 MiB | -0.0 % | 84.8 MiB | +0.8 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.66 ms | -4.3 % | 19.9 ms | -5.7 % | 6.0 MiB | -0.0 % | 77.4 MiB | +1.0 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.7 ms | -1.6 % | 98.9 ms | -1.5 % | 28.1 MiB | -5.2 % | 104.1 MiB | +34.1 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 5.62 ms | -7.8 % | 19.5 ms | -2.5 % | 5.4 MiB | -0.1 % | 73.4 MiB | -1.3 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 12.8 ms | +0.2 % | 54 ms | +3.7 % | 31.8 MiB | -0.0 % | 83.5 MiB | +11.9 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | -0.1 % | 57.3 ms | +0.4 % | 31.9 MiB | -0.0 % | 90.1 MiB | -1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 133 ms | +0.4 % | 890 ms | +1.1 % | 541.5 MiB | +0.0 % | 395.3 MiB | -5.1 % | 0.24 |  |
| FlatScan | hardwoodColumnar | 255 ms | +0.2 % | 1,058 ms | +0.7 % | 609.0 MiB | -0.0 % | 408.9 MiB | +4.2 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 372 ms | -5.9 % | 1,080 ms | -3.9 % | 287.3 MiB | -1.3 % | 860.2 MiB | -48.6 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.8 ms | -1.0 % | 136 ms | +0.0 % | 95.8 MiB | -0.0 % | 185.3 MiB | -1.7 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.7 ms | -0.9 % | 276 ms | -1.3 % | 99.3 MiB | +0.0 % | 222.9 MiB | +2.2 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.5 ms | +1.2 % | 611 ms | +0.7 % | 62.2 MiB | -17.6 % | 220.4 MiB | -0.9 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 180 ms | -2.7 % | 1,155 ms | -3.1 % | 75.8 MiB | -57.6 % | 236.7 MiB | -6.8 % | 0.74 |  |
| MixedRead | hardwoodColumnIdCity | 12.2 ms | -0.8 % | 62.3 ms | -0.8 % | 32.4 MiB | -0.0 % | 87.0 MiB | +0.0 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 18.8 ms | -0.8 % | 73.9 ms | -2.2 % | 35.1 MiB | -0.2 % | 99.1 MiB | +0.3 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 26.8 ms | +3.7 % | 177 ms | +5.9 % | 102.0 MiB | +0.3 % | 109.8 MiB | -0.8 % | 0.68 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60.1 ms | +0.7 % | 179 ms | +5.2 % | 112.3 MiB | -0.0 % | 120.9 MiB | -2.7 % | **0.92** |  |
| MixedRead | hardwoodRowIdCity | 41 ms | -1.2 % | 92 ms | +0.9 % | 29.7 MiB | -0.1 % | 86.1 MiB | -5.5 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 ms | -1.5 % | 93.6 ms | -3.9 % | 29.4 MiB | -0.1 % | 91.3 MiB | -9.5 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -0.1 % | 232 ms | +0.5 % | 82.6 MiB | +0.1 % | 128.9 MiB | +20.5 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 ms | -0.2 % | 198 ms | -1.4 % | 81.9 MiB | -0.3 % | 118.9 MiB | -5.6 % | **0.95** |  |
| NarrowScan | hardwoodColumnar | 92.3 ms | -2.8 % | 542 ms | -0.5 % | 268.6 MiB | -0.0 % | 167.1 MiB | +2.2 % | 0.62 |  |
| NarrowScan | hardwoodRowReaderIndexed | 165 ms | -4.1 % | 579 ms | +0.0 % | 80.2 MiB | -0.6 % | 252.7 MiB | +15.1 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,474 ms | -1.4 % | 18.3 s | -2.0 % | 6.1 GiB | -1.1 % | 200.6 MiB | -13.3 % | 0.29 |  |
| NestedScan | hardwoodRowReaderGeneric | 370 ms | -1.2 % | 813 ms | -5.1 % | 287.4 MiB | -6.8 % | 745.1 MiB | +3.2 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 331 ms | -1.0 % | 760 ms | -3.5 % | 234.6 MiB | -8.2 % | 432.1 MiB | -12.2 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.8 ms | +0.1 % | 335 ms | +0.4 % | 126.7 MiB | -0.1 % | 87.7 MiB | +0.2 % | **0.82** |  |
| NullableScan | hardwoodColumns[50] | 45 ms | +0.0 % | 249 ms | +0.9 % | 123.7 MiB | -0.0 % | 120.0 MiB | -1.5 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,304 ms | -0.4 % | 2,498 ms | -0.8 % | 1.1 GiB | -0.0 % | 143.3 MiB | -1.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | +0.6 % | 3,565 ms | -0.2 % | 1.1 GiB | -0.0 % | 804.4 MiB | +1.3 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 287 ms | -0.0 % | 175 ms | +55.6 % | 21.6 MiB | -0.3 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.7 ms | +0.0 % | 91.8 ms | +44.3 % | 7.1 MiB | -0.1 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 368 ms | +0.6 % | 1,050 ms | -4.8 % | 466.7 MiB | -0.1 % | 181.1 MiB | -4.7 % | 0.31 |  |
| S3Scan | hardwoodProjectedScan | 154 ms | -0.4 % | 254 ms | +1.1 % | 104.6 MiB | +0.0 % | 87.1 MiB | -40.2 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 200 ms | +3.7 % | 682 ms | -3.7 % | 315.8 MiB | -14.8 % | 356.6 MiB | +7.3 % | 0.13 |  |
| S3Scan | hardwoodWideFilteredScan | 271 ms | -0.5 % | 378 ms | +9.4 % | 39.9 MiB | +0.4 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 121 ms | -3.4 % | 921 ms | -3.2 % | 27.6 MiB | +1.4 % |  |  | 0.14 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 ms | +1.3 % | 73.3 ms | +1.1 % | 26.3 MiB | +0.2 % | 89.8 MiB | +1.6 % | 0.60 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.4 ms | -2.5 % | 87.3 ms | -1.2 % | 21.9 MiB | +0.3 % | 90.1 MiB | -1.6 % | **0.82** |  |
| WideScan | hardwoodColumnar | 187 ms | -48.2 % | 475 ms | -22.1 % | 190.0 MiB | -15.6 % | 394.1 MiB | -20.7 % | 0.57 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 249 ms | -1.1 % | 1,172 ms | -0.2 % | 106.4 MiB | -20.1 % |  |  | 0.61 | not settled |
| Write | hardwoodColumnar[ZSTD] | 94.5 ms | -0.6 % | 396 ms | -1.1 % | 64.5 MiB | -19.6 % | 143.8 MiB | +6.4 % | 0.72 |  |
| Write | hardwoodRow[ZSTD] | 224 ms | +0.0 % | 486 ms | -0.4 % | 102.8 MiB | -13.3 % |  |  | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes -5.2 % from 0ad7de0c6 to c56e692d6
- **improvement** FilterBenchmark.hardwoodRowReader[selective]: wall_ms -7.2 % from 0ad7de0c6 to c56e692d6
- **improvement** S3ScanBenchmark.hardwoodRemoteBesideWideRemote: alloc_bytes -14.8 % from c56e692d6 to af466e648
- **improvement** WriteBenchmark.hardwoodColumnar[ZSTD]: alloc_bytes -19.6 % from c56e692d6 to af466e648
- **improvement** WriteBenchmark.hardwoodRow[ZSTD]: alloc_bytes -13.2 % from c56e692d6 to af466e648
