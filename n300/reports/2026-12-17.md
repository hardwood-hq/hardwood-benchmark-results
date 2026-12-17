# Nightly 2026-12-17

| | |
|---|---|
| Version | 1.1.0-main08343e2-SNAPSHOT |
| Commit | [08343e2a0](https://github.com/hardwood-hq/hardwood/commit/08343e2a0e14c28706ecf00dfeed60b25a9a9cbe) |
| Run | 2026-12-17T03:02:12+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 219 ms | +0.8 % | 1,638 ms | +0.9 % | 369.8 MiB | +0.0 % | 152.0 MiB | -6.0 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 1,002 ms | -0.4 % | 2,510 ms | +1.2 % | 767.5 MiB | +0.0 % | 292.1 MiB | +0.6 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.401 ms | +0.6 % | 0.633 ms | +1.3 % | 39.3 KiB | -0.4 % | 71.3 MiB | -0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | -0.4 % | 52.5 ms | -0.4 % | 11.5 MiB | -0.6 % | 81.8 MiB | -1.5 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.7 ms | -2.1 % | 142 ms | -0.6 % | 32.7 MiB | -0.5 % | 107.1 MiB | +4.9 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.3 ms | -0.3 % | 86.6 ms | -0.8 % | 40.7 MiB | -0.0 % | 83.8 MiB | -4.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.67 ms | +0.4 % | 20.8 ms | +1.5 % | 6.0 MiB | -0.2 % | 74.3 MiB | -1.5 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.1 ms | +1.9 % | 99.3 ms | +3.3 % | 29.6 MiB | +0.0 % | 81.2 MiB | +3.3 % | **0.93** |  |
| Filter | hardwoodRowReader[selective] | 5.98 ms | -0.8 % | 20 ms | -1.5 % | 5.3 MiB | -0.2 % | 74.4 MiB | -0.2 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | +1.2 % | 51.2 ms | +1.7 % | 31.8 MiB | -0.0 % | 75.1 MiB | +0.3 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | +1.2 % | 56.4 ms | +0.9 % | 31.9 MiB | +0.0 % | 81.3 MiB | -9.8 % | **0.94** |  |
| FlatScan | columnarDrain | 134 ms | -2.7 % | 880 ms | -0.1 % | 540.8 MiB | -0.1 % | 434.0 MiB | -2.0 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 254 ms | -4.6 % | 1,062 ms | +1.0 % | 608.7 MiB | -0.0 % | 485.6 MiB | +22.6 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 381 ms | -11.8 % | 1,087 ms | -5.2 % | 292.4 MiB | -0.8 % | 941.9 MiB | -40.6 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 32 ms | +2.3 % | 139 ms | +2.7 % | 95.9 MiB | -0.0 % | 183.0 MiB | +0.2 % | 0.55 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.4 ms | +0.4 % | 284 ms | +2.3 % | 99.2 MiB | -0.0 % | 217.4 MiB | +0.0 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 101 ms | -0.4 % | 621 ms | -0.2 % | 74.3 MiB | -0.0 % | 226.0 MiB | -1.2 % | 0.78 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 198 ms | +0.2 % | 1,237 ms | +0.0 % | 170.8 MiB | +0.1 % | 252.2 MiB | -1.3 % | 0.79 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | +0.0 % | 65.3 ms | +1.9 % | 32.4 MiB | -0.0 % | 87.4 MiB | +2.3 % | **0.81** | not settled |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 ms | -0.4 % | 85 ms | +0.5 % | 44.2 MiB | -0.0 % | 94.7 MiB | -1.2 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 25.4 ms | +0.0 % | 165 ms | -0.2 % | 101.4 MiB | +0.5 % | 108.4 MiB | -0.3 % | 0.72 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.9 ms | +0.6 % | 176 ms | +0.7 % | 120.4 MiB | -0.3 % | 112.5 MiB | -2.6 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.8 ms | -0.0 % | 91.2 ms | +0.4 % | 29.6 MiB | -0.0 % | 98.4 MiB | -3.9 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | +0.0 % | 95 ms | +1.9 % | 29.4 MiB | +0.1 % | 98.0 MiB | -1.8 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | -0.0 % | 236 ms | +0.0 % | 83.0 MiB | -0.2 % | 109.9 MiB | +2.6 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 ms | +0.1 % | 200 ms | -0.5 % | 82.8 MiB | -0.4 % | 127.7 MiB | +11.7 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 94.3 ms | +1.4 % | 540 ms | +0.8 % | 268.6 MiB | -0.0 % | 144.6 MiB | -19.6 % | 0.63 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | +0.2 % | 568 ms | -0.3 % | 80.6 MiB | +0.1 % | 215.1 MiB | +0.2 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,694 ms | -0.2 % | 18,740 ms | -0.7 % | 6.2 GiB | +0.1 % | 230.5 MiB | +1.9 % | 0.31 |  |
| NestedScan | hardwoodRowReaderGeneric | 390 ms | -8.6 % | 867 ms | -3.3 % | 309.4 MiB | -0.0 % | 753.1 MiB | +8.7 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 421 ms | -3.5 % | 873 ms | -3.7 % | 256.2 MiB | -0.1 % | 783.6 MiB | +9.4 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 52.6 ms | +0.6 % | 360 ms | +0.0 % | 126.8 MiB | +0.0 % | 92.8 MiB | +8.0 % | 0.75 |  |
| NullableScan | hardwoodColumns[50] | 45 ms | -0.6 % | 276 ms | +0.3 % | 123.7 MiB | -0.0 % | 102.2 MiB | -2.1 % | **0.89** | not settled |
| OneBrc | hardwoodColumnIds | 1,308 ms | -0.1 % | 2,520 ms | -0.2 % | 1.1 GiB | +0.0 % | 143.1 MiB | -0.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 495 ms | +0.3 % | 3,586 ms | +0.2 % | 1.1 GiB | -0.0 % | 813.8 MiB | -6.0 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 309 ms | -0.9 % | 155 ms | +3.3 % | 21.8 MiB | +0.5 % | 73.8 MiB | +0.6 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | +0.7 % | 53.3 ms | -2.0 % | 7.2 MiB | +0.0 % | 74.0 MiB | +0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 503 ms | +4.4 % | 1,045 ms | -4.7 % | 467.4 MiB | -0.2 % | 189.6 MiB | -0.5 % | 0.23 |  |
| S3Scan | hardwoodProjectedScan | 174 ms | -0.9 % | 275 ms | +0.6 % | 105.4 MiB | -0.2 % | 134.5 MiB | +6.6 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 239 ms | -2.4 % | 686 ms | -0.9 % | 316.0 MiB | +0.0 % | 379.1 MiB | +15.7 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 310 ms | +0.6 % | 332 ms | +3.9 % | 39.7 MiB | +0.1 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.3 ms | +0.1 % | 71.5 ms | -3.0 % | 27.6 MiB | +0.0 % | 87.9 MiB | +4.5 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 ms | -1.0 % | 86.5 ms | -0.6 % | 21.9 MiB | -0.2 % | 79.8 MiB | -12.1 % | **0.82** |  |
| WideScan | hardwoodColumnar | 352 ms | -0.0 % | 583 ms | -1.1 % | 222.5 MiB | -0.7 % | 514.0 MiB | -4.9 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 276 ms |  | 1,348 ms |  | 131.3 MiB |  |  |  | 0.61 | not settled |
| Write | hardwoodColumnar[ZSTD] | 105 ms | +1.3 % | 409 ms | +0.2 % | 81.5 MiB | +0.1 % | 138.3 MiB | -3.8 % | 0.72 |  |
| Write | hardwoodRow[ZSTD] | 282 ms | -0.0 % | 622 ms | +0.0 % | 119.7 MiB | +0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodColumnIdTagsFiltered: cpu_ms -60.7 %, wall_ms -71.3 % from c37196860 to c44bfa9db
- **improvement** MixedReadBenchmark.hardwoodRowIdTags: cpu_ms -45.3 % from c44bfa9db to 163e440df
- **improvement** NestedScanBenchmark.hardwoodRowReaderGeneric: cpu_ms -45.1 % from 29c1af9c1 to c37196860
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: alloc_bytes -61.6 %, cpu_ms -44.4 % from 29c1af9c1 to c37196860
