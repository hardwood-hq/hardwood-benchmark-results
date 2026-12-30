# Nightly 2026-12-30

| | |
|---|---|
| Version | 1.2.0-mainaf466e6-SNAPSHOT |
| Commit | [af466e648](https://github.com/hardwood-hq/hardwood/commit/af466e648635e7914787ecadcdb1d03d4ae517f9) |
| Run | 2026-12-30T19:01:38+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.7 ms | -0.1 % | 359 ms | -0.1 % | 388.6 MiB | -0.0 % | 177.6 MiB | -1.3 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | +0.3 % | 574 ms | +0.3 % | 784.4 MiB | -0.2 % | 282.5 MiB | -0.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0964 ms | -1.9 % | 0.164 ms | -0.9 % | 38.7 KiB | -2.9 % | 72.2 MiB | +0.4 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.19 ms | -0.5 % | 14.3 ms | -1.6 % | 13.7 MiB | -0.3 % | 86.0 MiB | -5.2 % | 0.52 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.6 ms | -1.1 % | 37.2 ms | -1.4 % | 38.0 MiB | -0.2 % | 111.9 MiB | -2.1 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | +0.1 % | 31 ms | +1.1 % | 41.9 MiB | -0.0 % | 90.7 MiB | -5.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.04 ms | +0.7 % | 5.04 ms | -0.2 % | 5.9 MiB | -2.1 % | 76.1 MiB | -2.0 % | 0.31 |  |
| Filter | hardwoodRowReader[matchAll] | 8.08 ms | -1.6 % | 30.6 ms | -0.6 % | 29.3 MiB | -5.0 % | 105.5 MiB | -10.5 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.22 ms | -4.0 % | 5.46 ms | +2.6 % | 6.0 MiB | +0.6 % | 76.8 MiB | +0.8 % | 0.46 |  |
| FixedSizeListScan | columnFast[768] | 2.88 ms | +0.1 % | 14.7 ms | -1.6 % | 31.8 MiB | -0.0 % | 88.1 MiB | -1.3 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.58 ms | -0.4 % | 15.2 ms | -0.3 % | 31.9 MiB | -0.0 % | 90.0 MiB | +5.6 % | **0.96** |  |
| FlatScan | columnarDrain | 30.2 ms | -0.0 % | 324 ms | -0.5 % | 558.0 MiB | +0.0 % | 524.2 MiB | -0.3 % | 0.30 |  |
| FlatScan | hardwoodColumnar | 53.6 ms | -1.6 % | 343 ms | -0.2 % | 624.7 MiB | -0.1 % | 468.5 MiB | +1.4 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 84.2 ms | -0.9 % | 363 ms | -0.5 % | 309.6 MiB | -1.0 % | 607.9 MiB | +0.7 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.08 ms | +0.3 % | 42.5 ms | +0.7 % | 96.7 MiB | -0.0 % | 255.5 MiB | +5.2 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 ms | -0.3 % | 72 ms | -0.2 % | 93.6 MiB | -0.0 % | 242.0 MiB | -2.6 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.6 ms | -1.9 % | 161 ms | +4.6 % | 63.6 MiB | -20.4 % | 263.3 MiB | -9.4 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.3 ms | -9.7 % | 262 ms | -3.2 % | 89.3 MiB | -54.9 % | 429.8 MiB | +20.7 % | 0.71 |  |
| HardwoodBuild | verify | 37.0 s |  | 354.2 s |  |  |  |  |  |  |  |
| MixedRead | hardwoodColumnIdCity | 2.98 ms | -0.8 % | 22.9 ms | +2.1 % | 32.4 MiB | -0.0 % | 99.1 MiB | -0.4 % | **0.87** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.07 ms | -2.0 % | 27.2 ms | -6.4 % | 40.0 MiB | -0.1 % | 111.2 MiB | -11.3 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.09 ms | -0.9 % | 62.8 ms | +1.2 % | 98.3 MiB | +0.4 % | 124.9 MiB | -2.5 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15.1 ms | +0.5 % | 57.5 ms | +1.3 % | 112.0 MiB | +0.1 % | 141.4 MiB | +4.7 % | **0.94** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.44 ms | -1.7 % | 26.6 ms | +0.2 % | 30.2 MiB | -0.5 % | 106.9 MiB | -0.4 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9 ms | -1.8 % | 29.5 ms | +0.7 % | 30.3 MiB | -0.6 % | 123.2 MiB | +17.2 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | -0.0 % | 82.2 ms | +0.0 % | 82.1 MiB | +0.1 % | 104.1 MiB | -6.3 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 ms | +1.1 % | 72.3 ms | +2.0 % | 82.3 MiB | -0.1 % | 121.6 MiB | -6.1 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.1 ms | -0.2 % | 204 ms | -0.3 % | 270.0 MiB | +0.0 % | 384.8 MiB | -12.8 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 37.4 ms | -11.9 % | 219 ms | -1.3 % | 83.0 MiB | -0.0 % | 233.4 MiB | +1.5 % | **0.83** |  |
| NestedColumnScan | hardwoodColumnReaders | 481 ms | -4.0 % | 5,578 ms | -2.8 % | 6.2 GiB | -0.8 % | 342.1 MiB | -5.4 % | 0.49 |  |
| NestedScan | hardwoodRowReaderGeneric | 96.6 ms | -2.0 % | 238 ms | -4.7 % | 296.6 MiB | -5.9 % | 309.6 MiB | -25.2 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 88.3 ms | -3.7 % | 228 ms | -1.9 % | 243.6 MiB | -7.1 % | 305.0 MiB | -23.2 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.6 % | 103 ms | -0.4 % | 130.5 MiB | +0.0 % | 114.3 MiB | +4.7 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12 ms | -1.0 % | 79.6 ms | -1.0 % | 126.2 MiB | -0.1 % | 146.3 MiB | +0.9 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 279 ms | +2.2 % | 656 ms | +0.8 % | 1.1 GiB | -0.0 % | 158.9 MiB | +4.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.2 % | 1,184 ms | -0.1 % | 1.2 GiB | -0.0 % | 672.1 MiB | +7.8 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | -0.1 % | 27.5 ms | -8.3 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82 ms | +0.0 % | 21.5 ms | -3.4 % | 7.1 MiB | +0.5 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 165 ms | +0.7 % | 259 ms | +5.2 % | 475.2 MiB | +0.0 % | 223.3 MiB | +4.1 % | 0.17 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | +0.2 % | 70 ms | +5.0 % | 105.9 MiB | -0.0 % | 127.1 MiB | -4.1 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 116 ms | +0.5 % | 198 ms | -0.6 % | 339.9 MiB | -0.1 % | 388.3 MiB | -0.0 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms | -0.3 % | 84 ms | +16.7 % | 39.7 MiB | -0.0 % | 82.8 MiB | -0.1 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19 ms | -2.1 % | 265 ms | -1.9 % | 57.2 MiB | -2.1 % | 179.0 MiB | -2.9 % | 0.18 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.1 % | 21.4 ms | -0.6 % | 27.7 MiB | +0.1 % | 99.4 MiB | -0.1 % | 0.69 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.64 ms | -1.5 % | 23.5 ms | +1.6 % | 23.9 MiB | -1.0 % | 100.3 MiB | +3.4 % | **0.83** |  |
| WideScan | hardwoodColumnar | 55.2 ms | -47.6 % | 169 ms | -22.1 % | 189.9 MiB | -15.4 % | 349.7 MiB | +0.3 % | 0.56 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 64.4 ms | -1.6 % | 379 ms | +0.7 % | 112.8 MiB | -17.4 % | 437.1 MiB | +4.3 % | 0.64 |  |
| Write | hardwoodColumnar[ZSTD] | 19.8 ms | -2.2 % | 88.8 ms | -1.5 % | 67.5 MiB | -18.0 % | 143.0 MiB | +1.8 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 49.5 ms | -0.6 % | 106 ms | -1.8 % | 105.8 MiB | -12.4 % | 352.5 MiB | +106.1 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** HardwoodBuild.verify: cpu_ms +3.4 % from 5bd56abdc to 8b72a5e4c; side by side cpu_ms +0.4 %
- **unstable** MixedReadBenchmark.hardwoodColumnIdTagsFiltered: not settled in the last 3 nights (bimodal, bimodal, bimodal), since 0ad7de0c6
- **improvement** HardwoodBuild.verify: cpu_ms -14.1 %, wall_ms -17.3 % from 02f634a23 to 2f9b5a58e
- **improvement** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes -5.0 % from 0ad7de0c6 to c56e692d6
- **improvement** NarrowScanBenchmark.hardwoodRowReaderIndexed: wall_ms -11.4 % from 0ad7de0c6 to c56e692d6
- **improvement** TimeWindowBenchmark.hardwoodRowFiltered[last25pct]: alloc_bytes -1.1 % from 0ad7de0c6 to c56e692d6
- **improvement** FilterBenchmark.hardwoodRowReader[selective]: wall_ms -6.8 % from 0ad7de0c6 to c56e692d6
- **improvement** FlatScanBenchmark.hardwoodRowReaderIndexed: alloc_bytes -1.0 % from 0ad7de0c6 to c56e692d6
- **improvement** HardwoodBuild.verify: cpu_ms -36.3 %, wall_ms -41.8 % from 2f9b5a58e to 4a0a5b08d
- **improvement** WriteBenchmark.hardwoodColumnar[ZSTD]: alloc_bytes -18.2 % from c56e692d6 to af466e648
