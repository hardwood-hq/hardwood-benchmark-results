# Nightly 2026-12-31

| | |
|---|---|
| Version | 1.2.0-main7aafb95-SNAPSHOT |
| Commit | [7aafb950c](https://github.com/hardwood-hq/hardwood/commit/7aafb950ca78f29d32d2a521b87d4bfa6ef4113f) |
| Run | 2026-12-31T03:01:25+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | -0.5 % | 1,636 ms | +0.4 % | 369.4 MiB | -0.1 % | 165.4 MiB | +0.9 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 1,003 ms | +0.6 % | 2,560 ms | +2.4 % | 767.3 MiB | -0.0 % | 297.4 MiB | +2.4 % | **0.95** |  |
| BloomFilter | hardwoodBloom[absent] | 0.4 ms | -0.7 % | 0.623 ms | -1.8 % | 38.4 KiB | -3.0 % | 72.0 MiB | +0.5 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.4 % | 51.9 ms | -0.8 % | 11.4 MiB | -0.9 % | 77.8 MiB | -0.3 % | 0.39 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.1 ms | -0.6 % | 137 ms | -4.0 % | 32.8 MiB | +0.1 % | 91.1 MiB | -8.1 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.3 ms | -1.5 % | 86.1 ms | -3.2 % | 40.7 MiB | -0.0 % | 89.4 MiB | +5.5 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.66 ms | -2.5 % | 20.9 ms | -0.1 % | 6.0 MiB | +0.0 % | 76.0 MiB | -0.9 % | 0.36 | bimodal |
| Filter | hardwoodRowReader[matchAll] | 36.6 ms | -1.9 % | 97.8 ms | -2.6 % | 28.1 MiB | -5.2 % | 74.2 MiB | -4.5 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 5.61 ms | -8.0 % | 19.4 ms | -2.8 % | 5.4 MiB | -0.1 % | 73.0 MiB | -2.0 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | -2.3 % | 50.9 ms | -2.4 % | 31.8 MiB | -0.0 % | 74.3 MiB | -1.6 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -1.0 % | 55 ms | -3.5 % | 31.9 MiB | -0.0 % | 90.6 MiB | -0.5 % | **0.95** |  |
| FlatScan | columnarDrain | 130 ms | -2.9 % | 859 ms | -3.2 % | 540.8 MiB | -0.1 % | 434.2 MiB | +4.4 % | 0.25 |  |
| FlatScan | hardwoodColumnar | 251 ms | -1.4 % | 1,055 ms | +0.2 % | 608.7 MiB | -0.0 % | 380.7 MiB | -2.9 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 384 ms | -2.7 % | 1,080 ms | -2.7 % | 288.0 MiB | -1.1 % | 616.5 MiB | -61.3 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30 ms | -3.6 % | 132 ms | -3.4 % | 95.9 MiB | -0.0 % | 183.7 MiB | -1.1 % | 0.56 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 ms | -1.4 % | 277 ms | -0.6 % | 99.3 MiB | -0.0 % | 220.9 MiB | +1.2 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 96.5 ms | -1.9 % | 598 ms | -1.6 % | 62.2 MiB | -17.7 % | 216.1 MiB | -2.4 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 176 ms | -4.9 % | 1,132 ms | -5.0 % | 75.8 MiB | -57.6 % | 241.0 MiB | -5.1 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 12.2 ms | -0.9 % | 61.8 ms | -1.0 % | 32.4 MiB | -0.1 % | 87.1 MiB | +0.2 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 18.8 ms | -1.0 % | 72.8 ms | -3.7 % | 35.0 MiB | -0.3 % | 95.1 MiB | -3.7 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.5 ms | -1.6 % | 168 ms | -0.6 % | 102.0 MiB | +0.3 % | 107.1 MiB | -2.4 % | 0.72 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.6 ms | -0.1 % | 169 ms | -4.3 % | 112.4 MiB | +0.0 % | 119.3 MiB | -4.1 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 40.9 ms | -1.3 % | 91.2 ms | -0.4 % | 29.7 MiB | -0.1 % | 90.7 MiB | -0.6 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | -1.6 % | 93.9 ms | -3.6 % | 29.4 MiB | -0.1 % | 88.0 MiB | -10.3 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -0.2 % | 232 ms | +0.5 % | 83.2 MiB | +0.9 % | 108.3 MiB | +0.3 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 96.9 ms | -0.5 % | 199 ms | +0.5 % | 83.2 MiB | +1.4 % | 110.6 MiB | -10.4 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 94.3 ms | -0.6 % | 537 ms | -1.3 % | 268.7 MiB | +0.0 % | 161.1 MiB | -1.5 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 164 ms | -4.6 % | 579 ms | +0.0 % | 80.5 MiB | -0.2 % | 220.1 MiB | +0.2 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,467 ms | -1.7 % | 18.4 s | -2.0 % | 6.1 GiB | -1.0 % | 219.0 MiB | -2.8 % | 0.30 |  |
| NestedScan | hardwoodRowReaderGeneric | 370 ms | -1.0 % | 837 ms | -2.0 % | 287.6 MiB | -6.7 % | 564.1 MiB | -21.9 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 330 ms | -1.2 % | 758 ms | -3.7 % | 234.6 MiB | -8.2 % | 565.1 MiB | +30.8 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 48.6 ms | -0.4 % | 330 ms | -1.4 % | 126.7 MiB | -0.0 % | 91.3 MiB | +4.3 % | **0.82** |  |
| NullableScan | hardwoodColumns[50] | 44.6 ms | -0.9 % | 244 ms | -1.1 % | 123.7 MiB | -0.1 % | 123.2 MiB | +1.1 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,302 ms | -0.4 % | 2,508 ms | -0.3 % | 1.1 GiB | -0.0 % | 148.8 MiB | +3.8 % | **0.99** | not settled |
| OneBrc | hardwoodColumnSplits | 491 ms | +0.1 % | 3,560 ms | -0.3 % | 1.1 GiB | -0.0 % | 2.2 GiB | +176.4 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 286 ms | -0.1 % | 172 ms | +53.3 % | 21.7 MiB | +0.4 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 96.7 ms | +1.1 % | 77.3 ms | +21.4 % | 7.1 MiB | -0.1 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 365 ms | -0.1 % | 1,070 ms | +0.9 % | 466.6 MiB | -0.0 % | 166.1 MiB | -8.3 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 154 ms | -0.0 % | 270 ms | +7.4 % | 104.7 MiB | +0.1 % | 148.5 MiB | +2.0 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 194 ms | +0.6 % | 680 ms | -3.5 % | 370.3 MiB | -0.1 % | 272.0 MiB | -19.7 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 272 ms | -0.2 % | 350 ms | +1.4 % | 39.7 MiB | +0.0 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 121 ms | -3.3 % | 921 ms | -3.2 % | 27.3 MiB | +0.3 % |  |  | 0.14 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | -1.2 % | 73 ms | +0.6 % | 26.4 MiB | +0.3 % | 90.1 MiB | +2.1 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 ms | -2.1 % | 87.2 ms | -1.3 % | 21.9 MiB | +0.2 % | 81.1 MiB | -11.5 % | **0.82** |  |
| WideScan | hardwoodColumnar | 186 ms | -48.8 % | 468 ms | -23.2 % | 190.0 MiB | -15.5 % | 318.1 MiB | -31.5 % | 0.56 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 249 ms | -1.2 % | 1,164 ms | -0.9 % | 106.4 MiB | -20.1 % |  |  | 0.62 | not settled |
| Write | hardwoodColumnar[ZSTD] | 92.9 ms | -1.9 % | 395 ms | -1.1 % | 64.5 MiB | -19.6 % | 141.2 MiB | +1.3 % | 0.73 |  |
| Write | hardwoodRow[ZSTD] | 226 ms | +1.1 % | 490 ms | +0.8 % | 102.8 MiB | -13.3 % |  |  | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** S3ScanBenchmark.hardwoodLargeBloomLookup: cpu_ms +37.9 % from 0ad7de0c6 to c56e692d6; side by side cpu_ms +6.2 %
- **regression** S3ScanBenchmark.hardwoodProjectedScan: cpu_ms +6.6 % from af466e648 to 7aafb950c; side by side cpu_ms +0.5 %
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: alloc_bytes -16.7 % from c56e692d6 to af466e648
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: alloc_bytes -56.7 % from c56e692d6 to af466e648
- **improvement** NarrowScanBenchmark.hardwoodRowReaderIndexed: wall_ms -3.1 % from 0ad7de0c6 to c56e692d6
