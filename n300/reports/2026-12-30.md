# Nightly 2026-12-30

| | |
|---|---|
| Version | 1.2.0-mainc56e692-SNAPSHOT |
| Commit | [c56e692d6](https://github.com/hardwood-hq/hardwood/commit/c56e692d61fb2fcb14fad16b62409c0197b7a1e0) |
| Run | 2026-12-30T13:35:17+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 220 ms | +0.9 % | 1,648 ms | +1.5 % | 369.3 MiB | -0.1 % | 152.5 MiB | -10.7 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 1,007 ms | +1.0 % | 2,500 ms | +0.0 % | 765.8 MiB | -0.3 % | 291.4 MiB | +1.2 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.401 ms | -0.6 % | 0.63 ms | -0.6 % | 39.2 KiB | -1.2 % | 71.5 MiB | -0.2 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 9.86 ms | -2.9 % | 51.3 ms | -2.0 % | 11.5 MiB | -0.5 % | 76.9 MiB | -1.5 % | 0.41 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.8 ms | +3.1 % | 145 ms | +1.8 % | 32.8 MiB | +0.3 % | 104.1 MiB | +5.0 % | 0.28 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | -0.1 % | 88.6 ms | -0.4 % | 40.7 MiB | +0.0 % | 91.4 MiB | +8.7 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.76 ms | -2.2 % | 21.1 ms | +0.1 % | 5.9 MiB | -0.0 % | 76.1 MiB | -0.7 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 36.8 ms | -1.4 % | 100 ms | -0.4 % | 28.1 MiB | -5.1 % | 77.6 MiB | +0.0 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 5.63 ms | -7.7 % | 19.7 ms | -1.4 % | 5.4 MiB | +0.1 % | 77.9 MiB | +4.7 % | 0.53 |  |
| FixedSizeListScan | columnFast[768] | 12.8 ms | +0.6 % | 52.9 ms | +1.8 % | 31.8 MiB | +0.0 % | 83.1 MiB | +11.4 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.9 ms | +0.4 % | 57.2 ms | +0.4 % | 31.9 MiB | +0.0 % | 90.6 MiB | -0.5 % | **0.94** |  |
| FlatScan | columnarDrain | 136 ms | +2.4 % | 902 ms | +2.6 % | 541.5 MiB | +0.0 % | 408.0 MiB | -2.0 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 253 ms | -0.3 % | 1,050 ms | +0.0 % | 608.9 MiB | -0.0 % | 380.2 MiB | -3.1 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 373 ms | -5.6 % | 1,077 ms | -4.2 % | 287.9 MiB | -1.1 % | 673.5 MiB | -59.8 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.4 ms | +0.9 % | 138 ms | +0.9 % | 95.9 MiB | +0.0 % | 185.3 MiB | -1.7 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | -0.1 % | 277 ms | -0.9 % | 99.3 MiB | -0.0 % | 215.9 MiB | -1.1 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 ms | -0.1 % | 610 ms | +0.6 % | 74.7 MiB | -1.1 % |  |  | **0.81** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 183 ms | -1.1 % | 1,187 ms | -0.4 % | 175.2 MiB | -2.0 % | 250.3 MiB | -1.5 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 12.3 ms | +0.2 % | 63.2 ms | +0.6 % | 32.4 MiB | -0.0 % | 85.7 MiB | -1.4 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | -0.0 % | 75.5 ms | -0.1 % | 35.0 MiB | -0.3 % | 100.9 MiB | +2.2 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.9 ms | +0.1 % | 168 ms | +0.7 % | 101.3 MiB | -0.4 % | 105.9 MiB | -4.3 % | 0.72 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 60 ms | +0.6 % | 178 ms | +4.5 % | 112.7 MiB | +0.3 % | 128.5 MiB | +3.4 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41.1 ms | -1.0 % | 91.6 ms | +0.4 % | 29.7 MiB | -0.1 % | 83.4 MiB | -8.6 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.6 ms | -1.0 % | 95 ms | -2.5 % | 29.4 MiB | -0.0 % | 89.9 MiB | -10.9 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | +0.2 % | 236 ms | +2.2 % | 81.9 MiB | -0.7 % | 107.5 MiB | +0.5 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.5 ms | -0.1 % | 201 ms | +0.0 % | 82.0 MiB | -0.2 % | 89.5 MiB | -28.9 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 95.6 ms | +0.7 % | 545 ms | +0.2 % | 268.7 MiB | +0.0 % | 181.2 MiB | +10.7 % | 0.69 |  |
| NarrowScan | hardwoodRowReaderIndexed | 166 ms | -3.6 % | 583 ms | +0.8 % | 80.6 MiB | -0.1 % | 252.6 MiB | +15.0 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,498 ms | -0.4 % | 18.4 s | -1.5 % | 6.1 GiB | -0.9 % | 205.0 MiB | -11.4 % | 0.32 |  |
| NestedScan | hardwoodRowReaderGeneric | 372 ms | -0.6 % | 860 ms | +0.4 % | 287.9 MiB | -6.7 % | 703.1 MiB | -2.6 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 335 ms | +0.2 % | 813 ms | +3.3 % | 234.8 MiB | -8.1 % | 625.1 MiB | +27.0 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.9 ms | +0.2 % | 333 ms | -0.3 % | 126.8 MiB | +0.0 % | 86.9 MiB | -0.7 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45.1 ms | +0.1 % | 247 ms | +0.0 % | 123.8 MiB | +0.0 % | 123.7 MiB | +1.5 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,309 ms | +0.0 % | 2,512 ms | -0.2 % | 1.1 GiB | -0.0 % | 142.4 MiB | -1.8 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | +0.6 % | 3,564 ms | -0.2 % | 1.1 GiB | +0.0 % | 894.9 MiB | +12.7 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 287 ms | +0.2 % | 110 ms | -2.2 % | 21.6 MiB | -0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.9 ms | +0.2 % | 79.1 ms | +24.3 % | 7.1 MiB | -0.0 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 368 ms | +0.7 % | 1,003 ms | -9.1 % | 466.7 MiB | -0.1 % | 182.1 MiB | -4.2 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 152 ms | -1.3 % | 259 ms | +2.8 % | 104.3 MiB | -0.2 % | 156.2 MiB | +7.2 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 191 ms | -0.9 % | 716 ms | +1.1 % | 370.5 MiB | -0.0 % | 284.5 MiB | -14.4 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 272 ms | -0.2 % | 388 ms | +12.3 % | 39.7 MiB | +0.1 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 125 ms | -0.2 % | 951 ms | -0.0 % | 27.2 MiB | -0.1 % | 109.7 MiB | +4.7 % | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 ms | +0.8 % | 72.9 ms | +0.5 % | 26.3 MiB | -0.0 % | 89.3 MiB | +1.1 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.6 ms | -1.8 % | 86.7 ms | -1.9 % | 22.0 MiB | +0.8 % | 92.1 MiB | +0.5 % | **0.82** |  |
| WideScan | hardwoodColumnar | 337 ms | -7.1 % | 583 ms | -4.4 % | 223.2 MiB | -0.8 % | 521.1 MiB | +4.8 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 253 ms | +0.4 % | 1,202 ms | +2.3 % | 128.9 MiB | -3.2 % | 418.0 MiB | +1.0 % | 0.62 |  |
| Write | hardwoodColumnar[ZSTD] | 94.6 ms | -0.4 % | 404 ms | +0.7 % | 80.7 MiB | +0.6 % | 140.1 MiB | +3.6 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 223 ms | -0.3 % | 496 ms | +1.6 % | 119.0 MiB | +0.4 % | 138.5 MiB | -8.6 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes -5.1 % from 0ad7de0c6 to c56e692d6
- **improvement** FilterBenchmark.hardwoodRowReader[selective]: wall_ms -7.2 % from 0ad7de0c6 to c56e692d6
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: alloc_bytes -1.2 % from 0ad7de0c6 to c56e692d6
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: alloc_bytes -2.0 % from 0ad7de0c6 to c56e692d6
