# Nightly 2026-12-30

| | |
|---|---|
| Version | 1.2.0-main0ad7de0-SNAPSHOT |
| Commit | [0ad7de0c6](https://github.com/hardwood-hq/hardwood/commit/0ad7de0c65203c443c4cc334d83c983244b5ab9f) |
| Run | 2026-12-30T03:02:01+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 216 ms | -0.9 % | 1,618 ms | -0.4 % | 370.0 MiB | +0.1 % | 157.0 MiB | -8.1 % | 0.55 |  |
| BinaryScan | hardwoodRowStrings | 987 ms | -1.0 % | 2,460 ms | -1.6 % | 768.4 MiB | +0.1 % | 285.9 MiB | -0.7 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.4 ms | -0.8 % | 0.628 ms | -1.0 % | 39.4 KiB | -0.7 % | 71.6 MiB | +0.1 % | 0.67 |  |
| DictionaryFilter | hardwoodRowIn | 10.2 ms | +0.3 % | 52.3 ms | -0.0 % | 11.5 MiB | +0.0 % | 80.6 MiB | +3.2 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.6 ms | +0.1 % | 138 ms | -3.5 % | 32.8 MiB | +0.2 % | 107.3 MiB | +8.2 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | -0.3 % | 88.1 ms | -0.9 % | 40.7 MiB | -0.0 % | 85.7 MiB | +1.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.75 ms | -2.5 % | 21.5 ms | +1.9 % | 5.9 MiB | -0.1 % | 76.0 MiB | -0.8 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.5 ms | +0.5 % | 101 ms | +0.7 % | 29.6 MiB | +0.0 % | 78.2 MiB | +0.7 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.23 ms | +2.1 % | 22.8 ms | +14.0 % | 5.3 MiB | -1.0 % | 76.3 MiB | +2.5 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | -1.0 % | 53.3 ms | +2.4 % | 31.8 MiB | -0.0 % | 74.1 MiB | -0.7 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | -0.2 % | 56.9 ms | -0.2 % | 31.9 MiB | +0.0 % | 90.8 MiB | -0.4 % | **0.94** |  |
| FlatScan | columnarDrain | 131 ms | -1.0 % | 870 ms | -1.1 % | 541.9 MiB | +0.1 % | 420.1 MiB | +0.9 % | 0.27 |  |
| FlatScan | hardwoodColumnar | 256 ms | +0.8 % | 1,058 ms | +0.7 % | 609.0 MiB | -0.0 % | 430.9 MiB | +9.9 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 383 ms | -3.2 % | 1,093 ms | -2.7 % | 291.5 MiB | +0.1 % | 773.7 MiB | -53.8 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31 ms | -0.6 % | 135 ms | -1.1 % | 95.9 MiB | +0.0 % | 183.4 MiB | -2.7 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54 ms | -0.4 % | 277 ms | -0.9 % | 99.3 MiB | +0.0 % | 223.6 MiB | +2.5 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98.3 ms | -0.1 % | 605 ms | -0.1 % | 75.6 MiB | +0.0 % | 217.6 MiB | -2.2 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 185 ms | -0.3 % | 1,193 ms | +0.1 % | 179.0 MiB | +0.1 % | 275.0 MiB | +8.3 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 12.2 ms | -0.5 % | 64 ms | +1.9 % | 32.4 MiB | -0.0 % | 84.7 MiB | -2.6 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | -0.0 % | 75.5 ms | -0.1 % | 35.3 MiB | +0.4 % | 97.9 MiB | -0.9 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.5 ms | -1.4 % | 165 ms | -0.9 % | 100.6 MiB | -1.1 % | 113.0 MiB | +2.1 % | 0.73 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.7 ms | +0.0 % | 171 ms | +0.0 % | 111.8 MiB | -0.5 % | 133.5 MiB | +7.4 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41.4 ms | -0.3 % | 90.4 ms | -0.9 % | 29.7 MiB | -0.1 % | 91.4 MiB | +0.2 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 37 ms | -0.0 % | 96.3 ms | -1.1 % | 29.4 MiB | +0.1 % | 98.4 MiB | -2.5 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | +0.1 % | 231 ms | +0.0 % | 81.8 MiB | -0.9 % | 106.4 MiB | -0.6 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 ms | -0.2 % | 201 ms | +0.0 % | 82.1 MiB | -0.0 % | 125.6 MiB | -0.2 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 93 ms | -2.1 % | 541 ms | -0.7 % | 268.7 MiB | +0.0 % | 155.7 MiB | -4.8 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 172 ms | +0.1 % | 577 ms | -0.3 % | 80.5 MiB | -0.2 % | 270.1 MiB | +23.0 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,509 ms | -0.0 % | 18.5 s | -1.1 % | 6.1 GiB | -0.8 % | 206.8 MiB | -10.6 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 374 ms | -0.2 % | 867 ms | +1.2 % | 288.6 MiB | -6.5 % | 653.1 MiB | -9.6 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 331 ms | -0.8 % | 770 ms | -2.2 % | 235.4 MiB | -7.9 % | 681.1 MiB | +38.4 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.8 ms | +0.1 % | 334 ms | +0.0 % | 126.7 MiB | -0.0 % | 91.4 MiB | +4.5 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 44.9 ms | -0.3 % | 247 ms | +0.0 % | 123.8 MiB | +0.0 % | 119.2 MiB | -2.2 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,311 ms | +0.1 % | 2,492 ms | -1.0 % | 1.1 GiB | -0.0 % | 141.1 MiB | -2.6 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 493 ms | +0.5 % | 3,577 ms | +0.2 % | 1.1 GiB | +0.0 % | 2.2 GiB | +177.4 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 286 ms | -0.2 % | 102 ms | -8.9 % | 21.6 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.7 ms | +0.1 % | 55.5 ms | -12.9 % | 7.2 MiB | +0.4 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 364 ms | -0.5 % | 1,053 ms | -4.5 % | 466.2 MiB | -0.2 % | 178.4 MiB | -6.2 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 154 ms | -0.2 % | 251 ms | +0.0 % | 104.7 MiB | +0.1 % | 145.1 MiB | -0.4 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 190 ms | -1.1 % | 723 ms | +2.1 % | 370.6 MiB | -0.0 % | 349.9 MiB | +5.3 % | 0.14 | not settled |
| S3Scan | hardwoodWideFilteredScan | 271 ms | -0.5 % | 380 ms | +10.1 % | 39.8 MiB | +0.1 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 122 ms | -2.7 % | 928 ms | -2.5 % | 27.3 MiB | +0.3 % |  |  | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.4 ms | +1.0 % | 73.1 ms | +0.9 % | 26.3 MiB | -0.0 % | 88.4 MiB | +0.1 % | 0.61 | not settled |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.3 ms | +0.6 % | 88.6 ms | +0.3 % | 21.9 MiB | +0.1 % | 79.9 MiB | -12.8 % | **0.82** |  |
| WideScan | hardwoodColumnar | 363 ms | +0.1 % | 610 ms | +0.0 % | 225.1 MiB | +0.0 % | 479.1 MiB | -3.6 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 251 ms | -0.1 % | 1,180 ms | +0.4 % | 133.2 MiB | -0.0 % | 410.9 MiB | -0.7 % | 0.61 |  |
| Write | hardwoodColumnar[ZSTD] | 94.5 ms | -0.5 % | 398 ms | -0.7 % | 80.2 MiB | +0.1 % | 139.7 MiB | +3.3 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 224 ms | -0.0 % | 490 ms | +0.4 % | 118.5 MiB | -0.0 % | 159.7 MiB | +5.3 % | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** FilterBenchmark.hardwoodRowReader[selective]: cpu_ms +13.0 % from 4a0a5b08d to 0ad7de0c6; side by side cpu_ms +20.4 %
