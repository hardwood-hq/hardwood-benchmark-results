# Nightly 2027-01-02

| | |
|---|---|
| Version | 1.2.0-main6380a56-SNAPSHOT |
| Commit | [6380a5606](https://github.com/hardwood-hq/hardwood/commit/6380a5606a4ed7493a2d12674dd77893e049f381) |
| Run | 2027-01-02T03:01:23+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 79 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 242 ms | +10.5 % | 1,830 ms | +12.0 % | 392.7 MiB | +6.2 % | 183.6 MiB | +12.0 % | 0.44 |  |
| BinaryScan | hardwoodRowStrings | 1,007 ms | +1.0 % | 2,720 ms | +8.4 % | 789.8 MiB | +2.9 % | 220.1 MiB | -24.2 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.406 ms | +1.4 % | 0.624 ms | -1.0 % | 38.8 KiB | +0.7 % | 71.4 MiB | -0.3 % | 0.65 |  |
| DictionaryFilter | hardwoodRowIn | 10 ms | -0.5 % | 51.8 ms | -1.0 % | 13.7 MiB | +19.0 % | 85.9 MiB | +10.4 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 39.1 ms | -7.3 % | 129 ms | -8.8 % | 36.9 MiB | +12.6 % | 105.6 MiB | +6.0 % | 0.31 | not settled |
| Filter | hardwoodDefault[matchAll] | 19.1 ms | +9.3 % | 90.2 ms | +2.0 % | 41.8 MiB | +2.8 % | 84.0 MiB | -3.3 % | 0.75 |  |
| Filter | hardwoodDefault[selective] | 4.92 ms | +3.7 % | 17.1 ms | -17.0 % | 6.9 MiB | +16.6 % | 76.8 MiB | -0.4 % | 0.34 |  |
| Filter | hardwoodRowReader[matchAll] | 38.9 ms | +4.0 % | 99.6 ms | -0.8 % | 29.7 MiB | +5.8 % | 83.6 MiB | +9.4 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 6.2 ms | +9.4 % | 17.1 ms | -14.2 % | 6.4 MiB | +18.7 % | 76.6 MiB | +3.8 % | 0.48 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | -0.5 % | 51.5 ms | -0.5 % | 31.8 MiB | +0.0 % | 73.6 MiB | -2.0 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.5 % | 55.3 ms | -2.4 % | 31.9 MiB | +0.0 % | 91.6 MiB | +1.1 % | **0.94** |  |
| FlatScan | columnarDrain | 117 ms | -11.9 % | 853 ms | -2.9 % | 537.7 MiB | -0.6 % | 355.4 MiB | -14.7 % | 0.28 |  |
| FlatScan | hardwoodColumnar | 236 ms | -6.9 % | 1,018 ms | -3.3 % | 605.6 MiB | -0.5 % | 407.5 MiB | +5.8 % | **0.91** |  |
| FlatScan | hardwoodRowReaderIndexed | 359 ms | -6.3 % | 1,063 ms | -2.7 % | 230.9 MiB | -19.8 % | 466.4 MiB | -31.9 % | **0.95** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32.2 ms | +4.5 % | 133 ms | -1.3 % | 96.1 MiB | +0.3 % | 185.2 MiB | -0.1 % | 0.52 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.4 ms | -0.6 % | 280 ms | +1.1 % | 99.3 MiB | +0.0 % | 218.8 MiB | -1.0 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 96.8 ms | -1.2 % | 601 ms | -0.8 % | 62.2 MiB | -0.0 % | 216.4 MiB | -2.2 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 177 ms | -2.0 % | 1,133 ms | -1.9 % | 75.7 MiB | -0.2 % | 248.0 MiB | +2.7 % | 0.73 |  |
| MixedRead | hardwoodColumnIdCity | 13.6 ms | +11.5 % | 61.4 ms | -1.5 % | 32.3 MiB | -0.2 % | 99.3 MiB | +13.7 % | 0.69 |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19.4 ms | +2.6 % | 70.8 ms | -4.6 % | 39.9 MiB | +13.9 % | 108.6 MiB | +10.0 % | 0.79 |  |
| MixedRead | hardwoodColumnIdTags | 25.3 ms | -2.3 % | 166 ms | -1.8 % | 99.8 MiB | -2.1 % | 111.1 MiB | +1.2 % | 0.69 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 56.3 ms | -5.6 % | 172 ms | +1.0 % | 111.1 MiB | -1.1 % | 122.8 MiB | +1.6 % | **0.92** |  |
| MixedRead | hardwoodRowIdCity | 43 ms | +5.0 % | 93.8 ms | +2.3 % | 31.0 MiB | +4.2 % | 84.4 MiB | -6.9 % | **0.91** |  |
| MixedRead | hardwoodRowIdCityFiltered | 38.5 ms | +5.6 % | 97.7 ms | +2.1 % | 30.9 MiB | +5.3 % | 108.5 MiB | +18.8 % | **0.89** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -0.3 % | 222 ms | -4.3 % | 80.5 MiB | -2.5 % | 103.5 MiB | -4.4 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 96.9 ms | -0.4 % | 202 ms | +1.4 % | 79.9 MiB | -3.8 % | 118.7 MiB | -2.8 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 86.6 ms | -8.1 % | 577 ms | +6.6 % | 271.3 MiB | +1.0 % | 188.2 MiB | +15.1 % | 0.77 |  |
| NarrowScan | hardwoodRowReaderIndexed | 164 ms | -0.4 % | 590 ms | +2.9 % | 71.7 MiB | -11.0 % | 225.1 MiB | +2.5 % | **0.90** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,488 ms | +0.6 % | 18.4 s | +0.4 % | 6.1 GiB | +0.1 % | 229.5 MiB | +4.8 % | 0.29 |  |
| NestedScan | hardwoodRowReaderGeneric | 372 ms | +0.5 % | 833 ms | -0.4 % | 287.7 MiB | -0.0 % | 499.1 MiB | -30.9 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 331 ms | -0.5 % | 773 ms | -0.9 % | 234.6 MiB | -8.1 % | 528.1 MiB | -6.5 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 50.4 ms | +3.6 % | 318 ms | -4.3 % | 125.8 MiB | -0.7 % | 106.2 MiB | +21.3 % | 0.76 |  |
| NullableScan | hardwoodColumns[50] | 45.7 ms | +1.7 % | 237 ms | -3.7 % | 123.6 MiB | -0.1 % | 152.9 MiB | +25.3 % | **0.86** |  |
| OneBrc | hardwoodColumnIds | 1,304 ms | -0.3 % | 2,515 ms | +0.0 % | 1.1 GiB | +0.0 % | 142.7 MiB | -0.5 % | **0.99** | not settled |
| OneBrc | hardwoodColumnSplits | 490 ms | -0.3 % | 3,559 ms | -0.2 % | 1.1 GiB | +0.0 % | 724.6 MiB | -9.9 % | 0.01 | not settled |
| S3Scan | hardwoodFixedSizeBloomLookup | 288 ms | +0.4 % | 180 ms | +24.1 % | 21.7 MiB | +0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.4 ms | -0.2 % | 73.6 ms | -3.6 % | 7.1 MiB | +0.0 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 357 ms | -2.1 % | 1,047 ms | -0.3 % | 475.1 MiB | +1.8 % | 184.7 MiB | +2.0 % | 0.33 |  |
| S3Scan | hardwoodProjectedScan | 153 ms | -0.6 % | 264 ms | +3.9 % | 105.7 MiB | +1.0 % | 114.6 MiB | -21.3 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 193 ms | -0.4 % | 688 ms | -2.4 % | 370.6 MiB | +0.1 % | 243.3 MiB | -28.1 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 273 ms | +0.5 % | 338 ms | -3.6 % | 39.9 MiB | +0.3 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 111 ms | -9.3 % | 821 ms | -12.0 % | 47.7 MiB | +74.3 % | 102.8 MiB | +5.3 % | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.8 ms | +4.4 % | 64.4 ms | -11.3 % | 27.7 MiB | +5.2 % | 93.6 MiB | +6.0 % | 0.55 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28 ms | +1.8 % | 81.1 ms | -7.1 % | 24.9 MiB | +13.7 % | 88.6 MiB | +9.2 % | **0.80** |  |
| WideScan | hardwoodColumnar | 183 ms | -2.2 % | 468 ms | -1.4 % | 193.0 MiB | +1.5 % | 319.1 MiB | -19.0 % | 0.57 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 252 ms | +1.0 % | 1,182 ms | +0.6 % | 106.5 MiB | -20.0 % | 381.1 MiB | -8.8 % | 0.60 |  |
| Write | hardwoodColumnar[ZSTD] | 93.7 ms | -0.8 % | 397 ms | +0.2 % | 64.4 MiB | -0.0 % | 141.4 MiB | +1.2 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 224 ms | -0.1 % | 492 ms | +1.2 % | 102.8 MiB | -0.0 % | 243.1 MiB | +66.6 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it was not settled or bimodal for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** BinaryScanBenchmark.hardwoodColumnViews: alloc_bytes +6.2 %, cpu_ms +11.7 %, wall_ms +10.3 % from 67754ea75 to 6380a5606; side by side alloc_bytes +5.9 %, cpu_ms +12.6 %, wall_ms +11.9 %
- **regression** BinaryScanBenchmark.hardwoodRowStrings: alloc_bytes +3.0 % from 67754ea75 to 6380a5606; side by side alloc_bytes +2.6 %
- **regression** FilterBenchmark.hardwoodDefault[matchAll]: alloc_bytes +2.7 %, wall_ms +8.6 % from 67754ea75 to 6380a5606; side by side alloc_bytes +2.8 %, wall_ms +7.9 %
- **regression** FilterBenchmark.hardwoodDefault[selective]: alloc_bytes +16.1 %, cpu_ms -16.9 % from 67754ea75 to 6380a5606; side by side alloc_bytes +16.2 %
- **regression** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes +5.8 %, wall_ms +5.2 % from 67754ea75 to 6380a5606; side by side alloc_bytes +5.8 %, wall_ms +2.9 %
- **regression** FilterBenchmark.hardwoodRowReader[selective]: alloc_bytes +18.6 %, cpu_ms -15.3 %, wall_ms +10.1 % from 67754ea75 to 6380a5606; side by side alloc_bytes +18.7 %, wall_ms +10.2 %
- **regression** MixedReadBenchmark.hardwoodColumnIdCity: wall_ms +11.2 % from 67754ea75 to 6380a5606; side by side wall_ms +10.5 %
- **regression** MixedReadBenchmark.hardwoodColumnIdCityFiltered: alloc_bytes +13.6 % from 67754ea75 to 6380a5606; side by side alloc_bytes +13.4 %
- **regression** MixedReadBenchmark.hardwoodRowIdCityFiltered: wall_ms +5.3 % from 67754ea75 to 6380a5606; side by side wall_ms +5.6 %
- **regression** NarrowScanBenchmark.hardwoodColumnar: alloc_bytes +1.0 %, cpu_ms +7.1 % from 67754ea75 to 6380a5606; side by side alloc_bytes +1.1 %, cpu_ms +8.2 %
- **regression** NullableScanBenchmark.hardwoodColumns[10]: wall_ms +3.5 % from 67754ea75 to 6380a5606; side by side wall_ms +3.9 %
- **regression** S3ScanBenchmark.hardwoodMultiFileScan: alloc_bytes +1.8 % from 67754ea75 to 6380a5606; side by side alloc_bytes +1.8 %
- **regression** S3ScanBenchmark.hardwoodProjectedScan: alloc_bytes +1.0 % from 7aafb950c to 6380a5606
- **regression** TimeWindowBenchmark.hardwoodColumnFiltered[last25pct]: alloc_bytes +5.3 %, cpu_ms -11.7 % from 67754ea75 to 6380a5606
- **regression** TimeWindowBenchmark.hardwoodRowFiltered[last25pct]: alloc_bytes +13.8 %, cpu_ms -7.5 % from 67754ea75 to 6380a5606
- **not settled** OneBrcBenchmark.hardwoodColumnIds: for the last 3 nights, since 7aafb950c
- **improvement** FlatScanBenchmark.hardwoodColumnar: wall_ms -6.9 % from 67754ea75 to 6380a5606
- **improvement** FlatScanBenchmark.hardwoodRowReaderIndexed: alloc_bytes -22.8 % from 67754ea75 to 6380a5606
- **improvement** NarrowScanBenchmark.hardwoodRowReaderIndexed: alloc_bytes -11.0 % from 67754ea75 to 6380a5606
- **improvement** ScatteredFilterBenchmark.hardwoodColumns: alloc_bytes +74.7 %, cpu_ms -12.7 %, wall_ms -10.3 % from 67754ea75 to 6380a5606
