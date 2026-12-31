# Nightly 2026-12-31

| | |
|---|---|
| Version | 1.2.0-main7aafb95-SNAPSHOT |
| Commit | [7aafb950c](https://github.com/hardwood-hq/hardwood/commit/7aafb950ca78f29d32d2a521b87d4bfa6ef4113f) |
| Run | 2026-12-31T03:00:16+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.7 ms | +0.2 % | 359 ms | +0.0 % | 388.8 MiB | -0.0 % | 185.8 MiB | +3.8 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | +0.1 % | 574 ms | +0.0 % | 785.6 MiB | -0.0 % | 277.3 MiB | -2.2 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0971 ms | -1.2 % | 0.164 ms | -0.5 % | 38.7 KiB | -2.7 % | 71.8 MiB | -0.1 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.2 ms | +0.2 % | 14.5 ms | -0.3 % | 13.6 MiB | -0.6 % | 88.2 MiB | -0.3 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.6 ms | +0.5 % | 37 ms | -0.6 % | 38.0 MiB | -0.2 % | 110.6 MiB | -3.2 % | 0.32 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.3 % | 30.6 ms | -0.1 % | 42.0 MiB | +0.0 % | 92.6 MiB | -0.1 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.6 % | 5.05 ms | -0.0 % | 5.8 MiB | -2.9 % | 77.2 MiB | -0.5 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.11 ms | -1.2 % | 30.7 ms | -0.0 % | 29.3 MiB | -5.0 % | 104.6 MiB | -9.9 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.19 ms | -6.1 % | 5.39 ms | +1.3 % | 6.0 MiB | +0.1 % | 78.9 MiB | +3.2 % | 0.47 |  |
| FixedSizeListScan | columnFast[768] | 2.87 ms | -0.3 % | 14.7 ms | -0.9 % | 31.8 MiB | -0.0 % | 87.7 MiB | -1.6 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.6 ms | +0.3 % | 15.3 ms | +0.6 % | 31.9 MiB | -0.0 % | 87.7 MiB | +3.0 % | **0.96** |  |
| FlatScan | columnarDrain | 29.8 ms | -1.2 % | 322 ms | -0.9 % | 557.9 MiB | -0.0 % | 531.2 MiB | +1.2 % | 0.30 |  |
| FlatScan | hardwoodColumnar | 53.6 ms | -1.5 % | 341 ms | -0.6 % | 624.7 MiB | -0.0 % | 451.8 MiB | -2.2 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 84 ms | -1.1 % | 363 ms | -0.2 % | 309.2 MiB | -1.1 % | 585.9 MiB | -3.0 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.09 ms | +0.1 % | 42.6 ms | +0.5 % | 96.7 MiB | -0.0 % | 245.7 MiB | -0.4 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 ms | -0.3 % | 71.9 ms | -0.4 % | 93.6 MiB | -0.0 % | 251.0 MiB | +1.0 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.4 ms | -3.6 % | 156 ms | +1.4 % | 63.6 MiB | -20.5 % | 276.8 MiB | -4.2 % | **0.85** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.2 ms | -10.1 % | 266 ms | -1.4 % | 89.6 MiB | -54.7 % | 421.1 MiB | +16.7 % | 0.70 |  |
| HardwoodBuild | verify | 37.0 s | +0.0 % | 356.3 s | +0.6 % |  |  |  |  |  |  |
| MixedRead | hardwoodColumnIdCity | 2.99 ms | -0.4 % | 22.8 ms | +1.4 % | 32.4 MiB | -0.0 % | 98.1 MiB | -1.0 % | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.09 ms | -1.5 % | 27.3 ms | -5.4 % | 40.0 MiB | -0.0 % | 116.6 MiB | +4.8 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.08 ms | -1.1 % | 62.7 ms | +1.0 % | 98.3 MiB | +0.3 % | 121.7 MiB | -3.4 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.9 ms | -0.7 % | 56.9 ms | +0.3 % | 111.8 MiB | -0.1 % | 132.0 MiB | -2.3 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.42 ms | -1.7 % | 26.7 ms | +0.5 % | 30.2 MiB | -0.6 % | 105.2 MiB | -1.6 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.02 ms | -1.5 % | 29.6 ms | +1.0 % | 30.3 MiB | -0.5 % | 106.8 MiB | +1.7 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 38.5 ms | +1.9 % | 80.7 ms | -1.8 % | 82.0 MiB | -0.1 % | 102.9 MiB | -5.2 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.7 ms | -0.9 % | 70.6 ms | -0.4 % | 82.5 MiB | +0.1 % | 116.0 MiB | -8.7 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.1 ms | -0.3 % | 204 ms | -0.3 % | 270.0 MiB | -0.0 % | 433.2 MiB | +4.4 % | 0.41 |  |
| NarrowScan | hardwoodRowReaderIndexed | 37.5 ms | -11.6 % | 220 ms | -0.9 % | 82.9 MiB | -0.1 % | 249.0 MiB | +8.3 % | **0.83** |  |
| NestedColumnScan | hardwoodColumnReaders | 481 ms | -4.1 % | 5,560 ms | -3.1 % | 6.2 GiB | -0.8 % | 326.2 MiB | -8.4 % | 0.48 |  |
| NestedScan | hardwoodRowReaderGeneric | 96 ms | -1.9 % | 237 ms | -5.1 % | 296.9 MiB | -5.8 % | 305.5 MiB | -26.2 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 91.5 ms | +1.4 % | 235 ms | +1.2 % | 243.8 MiB | -7.0 % | 308.1 MiB | -22.4 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.6 % | 103 ms | +0.1 % | 130.5 MiB | -0.0 % | 110.3 MiB | +1.1 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12 ms | -1.1 % | 79.9 ms | -0.3 % | 126.2 MiB | -0.0 % | 152.4 MiB | +5.1 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 279 ms | +2.1 % | 657 ms | +0.7 % | 1.1 GiB | -0.0 % | 153.0 MiB | -0.7 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.8 ms | -0.1 % | 1,183 ms | -0.2 % | 1.2 GiB | -0.0 % | 478.4 MiB | -23.3 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | -0.1 % | 27.5 ms | -8.3 % | 21.5 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 81.8 ms | -0.3 % | 20.8 ms | -6.9 % | 7.1 MiB | +0.4 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 164 ms | -0.4 % | 249 ms | -0.6 % | 475.8 MiB | +0.1 % | 210.3 MiB | -3.1 % | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 111 ms | -0.4 % | 66 ms | -1.0 % | 105.8 MiB | -0.2 % | 128.6 MiB | -3.0 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 114 ms | -0.5 % | 198 ms | +0.0 % | 339.9 MiB | -0.1 % | 393.4 MiB | +1.3 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 204 ms | -0.2 % | 90 ms | +9.8 % | 39.7 MiB | -0.1 % | 82.5 MiB | -0.6 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19 ms | -2.3 % | 265 ms | -1.9 % | 58.7 MiB | +0.3 % | 189.3 MiB | +2.7 % | 0.18 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 ms | +0.0 % | 21.5 ms | -0.2 % | 27.7 MiB | +0.1 % | 96.8 MiB | -2.7 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.63 ms | -1.6 % | 23.5 ms | +1.6 % | 23.9 MiB | -0.9 % | 100.5 MiB | +0.9 % | **0.83** |  |
| WideScan | hardwoodColumnar | 55.9 ms | -46.9 % | 172 ms | -20.9 % | 189.9 MiB | -15.4 % | 282.0 MiB | -19.1 % | 0.55 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.5 ms | +0.1 % | 378 ms | +0.3 % | 112.8 MiB | -17.4 % | 442.0 MiB | +4.1 % | 0.64 |  |
| Write | hardwoodColumnar[ZSTD] | 19.7 ms | -2.6 % | 88.6 ms | -1.5 % | 67.4 MiB | -18.1 % | 142.7 MiB | +1.2 % | 0.78 |  |
| Write | hardwoodRow[ZSTD] | 49.3 ms | -0.8 % | 106 ms | -1.8 % | 105.8 MiB | -12.3 % | 476.9 MiB | +172.8 % | **0.84** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** BloomFilterBenchmark.hardwoodBloom[absent]: alloc_bytes -2.2 % from c56e692d6 to af466e648
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: alloc_bytes -21.2 % from c56e692d6 to af466e648
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: wall_ms -8.2 % from 0ad7de0c6 to c56e692d6
- **improvement** MixedReadBenchmark.hardwoodColumnIdCityFiltered: cpu_ms -5.3 % from 0ad7de0c6 to c56e692d6
- **improvement** NestedColumnScanBenchmark.hardwoodColumnReaders: wall_ms -5.5 % from 4a0a5b08d to 0ad7de0c6
- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: alloc_bytes -14.7 % from c56e692d6 to af466e648
- **improvement** WriteBenchmark.hardwoodRow[ZSTD]: alloc_bytes -12.4 % from c56e692d6 to af466e648
