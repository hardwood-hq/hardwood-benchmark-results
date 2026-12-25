# Nightly 2026-12-25

| | |
|---|---|
| Version | 1.2.0-mained34e98-SNAPSHOT |
| Commit | [ed34e989f](https://github.com/hardwood-hq/hardwood/commit/ed34e989f9e34b8949acd7b8aab6110e0337276b) |
| Run | 2026-12-25T03:02:05+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | -0.7 % | 1,622 ms | -0.7 % | 369.9 MiB | +0.1 % | 177.2 MiB | +8.3 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 996 ms | -0.6 % | 2,455 ms | -2.2 % | 768.3 MiB | +0.0 % | 285.3 MiB | -2.7 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.399 ms | +0.1 % | 0.628 ms | +0.4 % | 39.7 KiB | +1.1 % | 71.8 MiB | +0.4 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.2 ms | +0.5 % | 52.8 ms | +0.6 % | 11.7 MiB | +1.1 % | 77.6 MiB | -3.6 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.8 ms | +1.9 % | 145 ms | +4.2 % | 32.7 MiB | -1.1 % | 106.6 MiB | +5.4 % | 0.28 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | +0.4 % | 88.6 ms | +1.9 % | 40.7 MiB | +0.0 % | 84.0 MiB | -0.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.88 ms | +3.8 % | 21.5 ms | +2.1 % | 6.0 MiB | -0.3 % | 76.9 MiB | +0.5 % | 0.35 |  |
| Filter | hardwoodRowReader[matchAll] | 37.1 ms | +0.0 % | 99.6 ms | +0.7 % | 29.6 MiB | +0.0 % | 81.4 MiB | +4.0 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 6.06 ms | +0.7 % | 20.1 ms | -0.6 % | 5.4 MiB | +0.1 % | 73.9 MiB | -0.4 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.8 ms | +2.1 % | 51.8 ms | +2.1 % | 31.8 MiB | -0.0 % | 74.5 MiB | -0.9 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | +0.7 % | 57.3 ms | +2.1 % | 31.9 MiB | +0.0 % | 90.6 MiB | +0.0 % | **0.94** |  |
| FlatScan | columnarDrain | 133 ms | +1.4 % | 870 ms | +0.3 % | 541.3 MiB | -0.0 % | 450.8 MiB | +5.0 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 254 ms | -0.0 % | 1,048 ms | +1.2 % | 609.2 MiB | -0.1 % | 485.0 MiB | +21.6 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 405 ms | +6.2 % | 1,123 ms | +2.7 % | 293.4 MiB | +0.6 % | 1.8 GiB | +93.1 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.9 ms | -1.0 % | 135 ms | -1.1 % | 95.9 MiB | -0.0 % | 188.5 MiB | -0.0 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.3 ms | +0.4 % | 280 ms | +0.4 % | 99.3 MiB | +0.0 % | 226.1 MiB | +4.9 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.7 ms | +0.9 % | 606 ms | -0.4 % | 74.3 MiB | -0.1 % | 222.4 MiB | +2.2 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 190 ms | -2.7 % | 1,190 ms | -3.5 % | 171.0 MiB | +0.1 % | 251.5 MiB | -0.4 % | 0.79 |  |
| MixedRead | hardwoodColumnIdCity | 12.3 ms | +0.9 % | 62.8 ms | +1.2 % | 32.4 MiB | -0.0 % | 84.6 MiB | -2.6 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | -2.9 % | 75.3 ms | -3.1 % | 35.2 MiB | -20.4 % | 99.6 MiB | +2.0 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 26 ms | +1.1 % | 167 ms | -0.2 % | 101.8 MiB | +0.5 % | 111.3 MiB | +2.3 % | 0.72 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60 ms | +0.4 % | 170 ms | -2.7 % | 112.7 MiB | -6.5 % | 113.8 MiB | -3.5 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41.5 ms | +4.1 % | 91.2 ms | +0.9 % | 29.8 MiB | +0.5 % | 91.1 MiB | -7.9 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 ms | +0.2 % | 95.4 ms | +0.4 % | 29.4 MiB | -0.3 % | 102.3 MiB | +4.8 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | -1.9 % | 232 ms | -1.1 % | 82.9 MiB | +0.4 % | 106.5 MiB | -3.3 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.8 ms | +0.4 % | 203 ms | +0.5 % | 82.1 MiB | -0.9 % | 131.6 MiB | +10.8 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 95 ms | +3.3 % | 539 ms | +0.3 % | 268.7 MiB | +0.2 % | 163.7 MiB | -8.9 % | 0.70 |  |
| NarrowScan | hardwoodRowReaderIndexed | 170 ms | +0.3 % | 578 ms | +0.9 % | 80.2 MiB | -0.2 % | 315.6 MiB | +34.2 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,493 ms | +0.1 % | 18,600 ms | +0.5 % | 6.2 GiB | -0.0 % | 239.5 MiB | -2.9 % | 0.34 |  |
| NestedScan | hardwoodRowReaderGeneric | 374 ms | -0.1 % | 860 ms | +2.4 % | 308.6 MiB | +0.1 % | 749.1 MiB | -6.7 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 334 ms | -15.2 % | 788 ms | -8.8 % | 255.2 MiB | -0.1 % | 492.3 MiB | -26.7 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.8 ms | +1.1 % | 333 ms | +0.4 % | 126.7 MiB | -0.0 % | 89.8 MiB | +4.4 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45 ms | +0.4 % | 246 ms | +0.0 % | 123.7 MiB | -0.0 % | 120.0 MiB | -4.2 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,316 ms | -0.1 % | 2,525 ms | -0.3 % | 1.1 GiB | +0.0 % | 144.9 MiB | +0.0 % | **0.98** |  |
| OneBrc | hardwoodColumnSplits | 494 ms | +0.6 % | 3,580 ms | -0.1 % | 1.1 GiB | -0.0 % | 755.4 MiB | -12.8 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 286 ms |  | 132 ms |  | 21.7 MiB |  |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.9 ms |  | 53.6 ms |  | 7.1 MiB |  |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 367 ms |  | 1,140 ms |  | 467.4 MiB |  | 190.1 MiB |  | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 154 ms |  | 251 ms |  | 104.3 MiB |  | 136.1 MiB |  | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 193 ms |  | 703 ms |  | 370.7 MiB |  | 340.5 MiB |  | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 269 ms |  | 375 ms |  | 39.8 MiB |  |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 122 ms | -2.5 % | 930 ms | -2.1 % | 27.6 MiB | +1.5 % |  |  | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | -1.7 % | 72.2 ms | -1.1 % | 26.2 MiB | -4.8 % | 88.6 MiB | +5.6 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 ms | +0.0 % | 87.8 ms | +1.4 % | 21.8 MiB | -0.3 % | 91.6 MiB | +6.2 % | **0.82** |  |
| WideScan | hardwoodColumnar | 358 ms | +0.7 % | 590 ms | +1.1 % | 225.8 MiB | +1.2 % | 497.1 MiB | -11.7 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 261 ms | -0.8 % | 1,188 ms | +0.2 % | 132.2 MiB | +0.0 % | 400.1 MiB | -5.0 % | 0.57 |  |
| Write | hardwoodColumnar[ZSTD] | 96.5 ms | +0.4 % | 401 ms | +0.7 % | 79.9 MiB | -0.1 % | 130.5 MiB | -6.4 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 231 ms | -0.8 % | 504 ms | +0.0 % | 118.2 MiB | +0.0 % | 167.6 MiB | +10.1 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: wall_ms -3.4 % from db44d4fd0 to 495da97b3
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: wall_ms -15.1 % from db44d4fd0 to 495da97b3
- **improvement** TimeWindowBenchmark.hardwoodColumnFiltered[last25pct]: alloc_bytes -4.8 % from db44d4fd0 to 495da97b3
