# Nightly 2026-12-13

| | |
|---|---|
| Version | 1.1.0-main8b72a5e-SNAPSHOT |
| Commit | [8b72a5e4c](https://github.com/hardwood-hq/hardwood/commit/8b72a5e4ce509be66bf48391fd631ecce4f0abda) |
| Run | 2026-12-13T03:02:13+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 53 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | +1.3 % | 1,624 ms | +1.4 % | 369.4 MiB | -0.1 % | 157.9 MiB | +1.3 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,004 ms | -0.1 % | 2,500 ms | +1.2 % | 767.5 MiB | -0.0 % | 281.6 MiB | -3.0 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.398 ms | -1.6 % | 0.625 ms | -2.7 % | 39.5 KiB | +0.3 % | 71.8 MiB | +0.0 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.9 % | 52.7 ms | +0.6 % | 11.6 MiB | +0.7 % | 79.7 MiB | -2.2 % | 0.42 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.9 ms | +2.8 % | 148 ms | +4.0 % | 32.8 MiB | -0.3 % | 102.1 MiB | -0.5 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | -1.4 % | 87.6 ms | -3.1 % | 40.7 MiB | -0.1 % | 93.6 MiB | +10.4 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.62 ms | -6.0 % | 19.1 ms | -6.8 % | 6.0 MiB | +0.1 % | 74.9 MiB | -2.1 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.3 ms | -0.2 % | 94.6 ms | -5.0 % | 29.6 MiB | -0.1 % | 78.6 MiB | -3.3 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.06 ms | +0.3 % | 20.3 ms | +0.6 % | 5.3 MiB | -0.1 % | 73.7 MiB | -1.7 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | +1.2 % | 50.5 ms | +1.5 % | 31.8 MiB | -0.0 % | 75.1 MiB | +0.3 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | +0.1 % | 55 ms | +1.3 % | 31.9 MiB | -0.1 % | 89.6 MiB | -1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 141 ms | +1.4 % | 902 ms | +1.5 % | 540.8 MiB | -0.0 % | 440.3 MiB | -9.9 % | 0.41 |  |
| FlatScan | hardwoodColumnar | 267 ms | -0.1 % | 1,035 ms | -1.7 % | 608.3 MiB | -0.0 % | 396.0 MiB | -4.2 % | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 437 ms | +2.3 % | 1,147 ms | +1.5 % | 294.9 MiB | +0.4 % | 1.7 GiB | +1.7 % | **0.93** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.8 ms | -2.3 % | 142 ms | -4.2 % | 97.2 MiB | -0.1 % | 185.7 MiB | +0.5 % | 0.54 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | +0.4 % | 279 ms | +0.0 % | 99.2 MiB | -0.0 % | 215.4 MiB | -0.7 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.6 ms | +1.3 % | 615 ms | +1.0 % | 74.3 MiB | +0.0 % | 224.9 MiB | +5.4 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 195 ms | -0.2 % | 1,233 ms | -0.1 % | 170.1 MiB | -0.1 % | 252.6 MiB | -0.5 % | 0.80 |  |
| MixedRead | hardwoodColumnIdCity | 12.6 ms | -1.7 % | 63 ms | -3.6 % | 32.4 MiB | -0.1 % | 87.1 MiB | +1.5 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 20.1 ms | -12.6 % | 84.4 ms | -8.3 % | 44.2 MiB | -0.0 % | 95.9 MiB | +2.6 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 25.4 ms | -13.7 % | 163 ms | -17.1 % | 101.1 MiB | -0.8 % | 108.7 MiB | -10.3 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.2 ms | -3.8 % | 175 ms | -15.9 % | 120.7 MiB | -1.3 % | 114.6 MiB | -6.3 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +0.8 % | 90.8 ms | -0.2 % | 29.6 MiB | +0.2 % | 104.4 MiB | -1.8 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.3 ms | -0.0 % | 93.9 ms | -2.2 % | 29.4 MiB | +0.2 % | 99.8 MiB | +0.6 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 133 ms | -0.8 % | 235 ms | -10.7 % | 83.4 MiB | -1.3 % | 108.4 MiB | -1.7 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.5 ms | -0.8 % | 204 ms | -10.9 % | 83.6 MiB | -1.0 % | 126.9 MiB | +10.9 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 94.5 ms | +1.6 % | 535 ms | -0.7 % | 268.8 MiB | +0.1 % | 175.6 MiB | +8.2 % | 0.70 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | -0.9 % | 568 ms | -0.3 % | 80.5 MiB | +0.1 % | 224.1 MiB | -13.0 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,721 ms | +1.7 % | 18,870 ms | +0.0 % | 6.2 GiB | +2.6 % | 226.3 MiB | +1.3 % | 0.30 |  |
| NestedScan | hardwoodRowReaderTyped | 136 ms | -14.5 % | 348 ms | -10.9 % | 120.6 MiB | -26.4 % | 286.9 MiB | -52.7 % | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 52.2 ms | -1.9 % | 360 ms | -0.7 % | 126.7 MiB | -0.1 % | 86.9 MiB | -0.8 % | 0.75 | not settled |
| NullableScan | hardwoodColumns[50] | 45.1 ms | -0.6 % | 273 ms | -1.2 % | 123.7 MiB | -0.1 % | 99.9 MiB | -0.9 % | **0.89** | not settled |
| OneBrc | hardwoodColumnIds | 1,309 ms | +0.2 % | 2,522 ms | -0.3 % | 1.1 GiB | -0.0 % | 141.9 MiB | -1.8 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | -0.0 % | 3,578 ms | -0.4 % | 1.1 GiB | -0.0 % | 683.8 MiB | -0.6 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 311 ms | +1.3 % | 132 ms | +15.2 % | 21.6 MiB | +0.0 % | 73.8 MiB | +0.9 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 111 ms | -1.3 % | 50 ms | -5.7 % | 7.1 MiB | -0.2 % | 73.4 MiB | -0.6 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 482 ms | -1.8 % | 1,045 ms | -5.3 % | 468.0 MiB | -0.1 % | 188.1 MiB | -4.3 % | 0.24 |  |
| S3Scan | hardwoodProjectedScan | 173 ms | -1.4 % | 273 ms | +0.0 % | 105.6 MiB | +0.0 % | 110.5 MiB | -14.0 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 243 ms | -0.4 % | 692 ms | +3.6 % | 316.3 MiB | +0.1 % | 327.7 MiB | -1.7 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 305 ms | -1.2 % | 350 ms | +11.1 % | 39.6 MiB | -0.0 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | +0.8 % | 73.8 ms | +1.0 % | 27.6 MiB | -0.1 % | 83.6 MiB | +1.7 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.8 ms | +0.5 % | 86.5 ms | -1.2 % | 21.8 MiB | -0.5 % | 77.0 MiB | -15.2 % | **0.82** |  |
| WideScan | hardwoodColumnar | 353 ms | +1.3 % | 583 ms | +0.6 % | 223.9 MiB | -2.3 % | 534.0 MiB | +6.6 % | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 101 ms | -0.3 % | 412 ms | +0.7 % | 81.6 MiB | +0.1 % | 140.8 MiB | +1.7 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 281 ms | +0.8 % | 615 ms | +2.1 % | 119.7 MiB | +0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** MixedReadBenchmark.hardwoodColumnIdCityFiltered: wall_ms -71.4 % from c44bfa9db to 163e440df
- **improvement** MixedReadBenchmark.hardwoodColumnIdTags: cpu_ms -26.6 %, wall_ms -21.3 % from 163e440df to 5bd56abdc
- **improvement** MixedReadBenchmark.hardwoodRowIdCity: wall_ms -49.9 % from c44bfa9db to 163e440df
