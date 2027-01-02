# Nightly 2027-01-02

| | |
|---|---|
| Version | 1.2.0-main6380a56-SNAPSHOT |
| Commit | [6380a5606](https://github.com/hardwood-hq/hardwood/commit/6380a5606a4ed7493a2d12674dd77893e049f381) |
| Run | 2027-01-02T03:00:16+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 60 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39 ms | -1.8 % | 382 ms | +6.2 % | 427.1 MiB | +9.9 % | 293.8 MiB | +63.3 % | **0.92** |  |
| BinaryScan | hardwoodRowStrings | 226 ms | +2.2 % | 594 ms | +3.5 % | 822.3 MiB | +4.7 % | 326.3 MiB | +15.5 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0985 ms | +1.2 % | 0.166 ms | +0.2 % | 39.1 KiB | +1.0 % | 71.4 MiB | -0.6 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.21 ms | +0.4 % | 13.2 ms | -9.4 % | 14.4 MiB | +5.6 % | 88.3 MiB | +0.1 % | 0.55 |  |
| DictionaryFilter | hardwoodRowLtWide | 8.9 ms | -16.3 % | 35.6 ms | -4.5 % | 40.1 MiB | +5.7 % | 118.2 MiB | +4.7 % | 0.38 |  |
| Filter | hardwoodDefault[matchAll] | 4.75 ms | -2.3 % | 31.6 ms | +3.2 % | 44.2 MiB | +5.4 % | 107.5 MiB | +16.0 % | **0.83** |  |
| Filter | hardwoodDefault[selective] | 0.975 ms | -5.8 % | 2.88 ms | -43.0 % | 6.7 MiB | +13.1 % | 77.1 MiB | -0.2 % | 0.30 |  |
| Filter | hardwoodRowReader[matchAll] | 8.06 ms | -1.7 % | 29.9 ms | -2.7 % | 31.9 MiB | +8.8 % | 101.7 MiB | -12.3 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 1.2 ms | -1.3 % | 3.08 ms | -42.8 % | 6.0 MiB | -0.1 % | 77.0 MiB | +0.4 % | 0.44 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms | -0.7 % | 14.6 ms | -0.9 % | 31.8 MiB | +0.0 % | 91.8 MiB | +4.2 % | **0.92** |  |
| FixedSizeListScan | rowFast[768] | 4.55 ms | -0.8 % | 15 ms | -0.8 % | 31.9 MiB | +0.0 % | 86.6 MiB | -0.7 % | **0.97** |  |
| FlatScan | columnarDrain | 26.6 ms | -11.7 % | 339 ms | +4.6 % | 548.8 MiB | -1.6 % | 434.1 MiB | -17.8 % | 0.39 |  |
| FlatScan | hardwoodColumnar | 52.2 ms | -2.7 % | 318 ms | -7.5 % | 616.1 MiB | -1.4 % | 429.8 MiB | -7.0 % | **0.93** |  |
| FlatScan | hardwoodRowReaderIndexed | 78.6 ms | -6.6 % | 322 ms | -11.3 % | 242.0 MiB | -21.8 % | 393.0 MiB | -33.8 % | **0.95** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 6.7 ms | -5.0 % | 37 ms | -12.5 % | 97.2 MiB | +0.5 % | 228.8 MiB | -6.9 % | 0.64 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 9.32 ms | +9.9 % | 71.1 ms | -1.3 % | 93.7 MiB | +0.1 % | 233.3 MiB | -6.6 % | 0.39 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.1 ms | -3.1 % | 156 ms | +0.4 % | 63.6 MiB | -0.0 % | 261.3 MiB | -5.8 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.4 ms | -1.0 % | 259 ms | -2.4 % | 89.6 MiB | -0.0 % | 400.5 MiB | -4.9 % | 0.70 |  |
| HardwoodBuild | verify | 47.3 s | +27.9 % | 514.9 s | +44.5 % |  |  |  |  |  |  |
| MixedRead | hardwoodColumnIdCity | 3.11 ms | +3.7 % | 22.7 ms | -0.2 % | 32.3 MiB | -0.3 % | 115.7 MiB | +16.7 % | 0.66 |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.5 ms | +7.5 % | 26 ms | -4.6 % | 43.1 MiB | +7.7 % | 110.8 MiB | -0.4 % | 0.80 |  |
| MixedRead | hardwoodColumnIdTags | 6.06 ms | -0.6 % | 60.4 ms | -3.6 % | 99.1 MiB | +0.9 % | 120.2 MiB | -4.5 % | **0.81** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 13.6 ms | -9.3 % | 56.1 ms | -1.1 % | 113.4 MiB | +1.4 % | 136.2 MiB | +0.8 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 9.12 ms | +8.1 % | 26.8 ms | +0.7 % | 31.7 MiB | +4.9 % | 126.6 MiB | +17.9 % | **0.89** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.74 ms | +6.4 % | 28.7 ms | -2.5 % | 31.9 MiB | +4.9 % | 118.2 MiB | +12.3 % | **0.89** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | +0.1 % | 80.7 ms | -1.8 % | 83.7 MiB | +2.0 % | 106.8 MiB | +0.4 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.8 ms | -1.4 % | 71.4 ms | +0.8 % | 83.9 MiB | +1.7 % | 114.8 MiB | -5.6 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 25.3 ms | -10.2 % | 207 ms | +1.6 % | 272.9 MiB | +1.1 % | 437.6 MiB | +5.2 % | 0.48 |  |
| NarrowScan | hardwoodRowReaderIndexed | 36.1 ms | -3.8 % | 219 ms | -0.6 % | 71.2 MiB | -14.0 % | 276.3 MiB | +18.4 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 479 ms | -0.4 % | 5,470 ms | -1.9 % | 6.2 GiB | +0.1 % | 321.0 MiB | -6.2 % | 0.50 |  |
| NestedScan | hardwoodRowReaderGeneric | 96.7 ms | +0.0 % | 235 ms | -1.5 % | 297.7 MiB | +0.3 % | 307.6 MiB | -6.8 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 90.3 ms | +1.5 % | 228 ms | -1.8 % | 244.1 MiB | +0.1 % | 307.3 MiB | -3.8 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12 ms | -3.8 % | 96.1 ms | -7.1 % | 129.1 MiB | -1.0 % | 134.5 MiB | +21.9 % | **0.89** |  |
| NullableScan | hardwoodColumns[50] | 11.5 ms | -4.5 % | 74.5 ms | -7.0 % | 125.9 MiB | -0.2 % | 146.2 MiB | -4.1 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 276 ms | +0.8 % | 654 ms | +0.2 % | 1.1 GiB | +0.0 % | 154.4 MiB | +0.9 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.6 ms | -0.1 % | 1,184 ms | -0.2 % | 1.2 GiB | +0.0 % | 872.7 MiB | +40.0 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | +0.0 % | 30 ms | +0.0 % | 21.5 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 81.9 ms | -0.2 % | 22.3 ms | +0.0 % | 7.1 MiB | -0.0 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 165 ms | +0.3 % | 247 ms | -4.4 % | 479.2 MiB | +0.7 % | 213.6 MiB | -1.5 % | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 111 ms | -0.7 % | 75.6 ms | +11.5 % | 107.3 MiB | +1.3 % | 134.1 MiB | +1.1 % | 0.07 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms | -0.2 % | 208 ms | +4.5 % | 340.1 MiB | +0.0 % | 271.7 MiB | -30.1 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 204 ms | -0.1 % | 82 ms | -6.8 % | 39.7 MiB | +0.1 % | 81.1 MiB | -1.6 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 17.3 ms | -10.1 % | 236 ms | -11.9 % | 69.8 MiB | +19.3 % | 190.7 MiB | +5.9 % | 0.22 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.21 ms | -0.8 % | 19.8 ms | -7.7 % | 31.2 MiB | +12.9 % | 94.8 MiB | -4.7 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.67 ms | +0.5 % | 21.8 ms | -7.3 % | 28.1 MiB | +17.4 % | 112.6 MiB | +12.2 % | **0.84** |  |
| WideScan | hardwoodColumnar | 55.6 ms | -0.5 % | 163 ms | -6.2 % | 193.6 MiB | +1.9 % | 242.9 MiB | -27.5 % | 0.55 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.8 ms | -1.1 % | 375 ms | -0.6 % | 112.7 MiB | -0.1 % | 378.4 MiB | -12.6 % | 0.65 |  |
| Write | hardwoodColumnar[ZSTD] | 19.8 ms | -0.3 % | 88.6 ms | -0.2 % | 67.4 MiB | -0.1 % | 140.3 MiB | -1.7 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 49.5 ms | -0.1 % | 106 ms | -0.6 % | 105.7 MiB | -0.0 % | 413.1 MiB | +17.2 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it was not settled or bimodal for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** BinaryScanBenchmark.hardwoodColumnViews: alloc_bytes +9.9 %, cpu_ms +6.9 % from 67754ea75 to 6380a5606
- **regression** BinaryScanBenchmark.hardwoodRowStrings: alloc_bytes +4.6 % from 67754ea75 to 6380a5606
- **regression** FilterBenchmark.hardwoodDefault[matchAll]: alloc_bytes +5.4 % from 67754ea75 to 6380a5606
- **regression** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes +8.9 % from 67754ea75 to 6380a5606
- **regression** FloatEncodingBenchmark.hardwoodRead[ZSTD][BYTE_STREAM_SPLIT]: wall_ms +9.7 % from 67754ea75 to 6380a5606
- **regression** HardwoodBuild.verify: cpu_ms +44.8 %, wall_ms +28.3 % from 67754ea75 to 6380a5606
- **regression** MixedReadBenchmark.hardwoodColumnIdCity: wall_ms +3.9 % from 67754ea75 to 6380a5606
- **regression** MixedReadBenchmark.hardwoodColumnIdCityFiltered: alloc_bytes +7.6 %, wall_ms +7.0 % from 67754ea75 to 6380a5606
- **regression** MixedReadBenchmark.hardwoodRowIdCityFiltered: wall_ms +6.2 % from 67754ea75 to 6380a5606
- **regression** S3ScanBenchmark.hardwoodProjectedScan: alloc_bytes +1.3 % from 67754ea75 to 6380a5606
- **regression** TimeWindowBenchmark.hardwoodColumnFiltered[last25pct]: alloc_bytes +12.9 %, cpu_ms -8.3 % from 67754ea75 to 6380a5606
- **regression** TimeWindowBenchmark.hardwoodRowFiltered[last25pct]: alloc_bytes +17.5 %, cpu_ms -6.2 % from 67754ea75 to 6380a5606
- **improvement** DictionaryFilterBenchmark.hardwoodRowLtWide: alloc_bytes +5.5 %, wall_ms -17.9 % from 67754ea75 to 6380a5606
- **improvement** FilterBenchmark.hardwoodDefault[selective]: cpu_ms -43.6 %, wall_ms -5.9 % from 67754ea75 to 6380a5606
- **improvement** FilterBenchmark.hardwoodRowReader[selective]: cpu_ms -42.4 % from 67754ea75 to 6380a5606
- **improvement** FlatScanBenchmark.columnarDrain: wall_ms -12.8 % from 67754ea75 to 6380a5606
- **improvement** FlatScanBenchmark.hardwoodColumnar: alloc_bytes -1.4 %, cpu_ms -6.5 % from 67754ea75 to 6380a5606
- **improvement** FlatScanBenchmark.hardwoodRowReaderIndexed: alloc_bytes -21.8 %, cpu_ms -11.7 %, wall_ms -8.7 % from 67754ea75 to 6380a5606
- **improvement** FloatEncodingBenchmark.hardwoodRead[ZSTD][ALP]: cpu_ms -12.3 %, wall_ms -5.0 % from 67754ea75 to 6380a5606
- **improvement** NarrowScanBenchmark.hardwoodColumnar: alloc_bytes +1.1 %, wall_ms -9.8 % from 67754ea75 to 6380a5606
- **improvement** NarrowScanBenchmark.hardwoodRowReaderIndexed: alloc_bytes -14.1 % from 67754ea75 to 6380a5606
- **improvement** NullableScanBenchmark.hardwoodColumns[10]: alloc_bytes -1.0 %, cpu_ms -6.8 %, wall_ms -3.9 % from 67754ea75 to 6380a5606
- **improvement** NullableScanBenchmark.hardwoodColumns[50]: cpu_ms -6.9 %, wall_ms -5.1 % from 67754ea75 to 6380a5606
- **improvement** ScatteredFilterBenchmark.hardwoodColumns: alloc_bytes +19.9 %, cpu_ms -12.3 %, wall_ms -10.3 % from 67754ea75 to 6380a5606
