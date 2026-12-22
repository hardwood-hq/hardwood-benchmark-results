# Nightly 2026-12-22

| | |
|---|---|
| Version | 1.1.0-main6649816-SNAPSHOT |
| Commit | [664981619](https://github.com/hardwood-hq/hardwood/commit/66498161922d13ac627582a7e8f0a0a88fc8e205) |
| Run | 2026-12-22T03:02:11+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 77 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 218 ms | -1.0 % | 1,624 ms | -0.6 % | 369.6 MiB | -0.1 % | 174.2 MiB | +7.6 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 994 ms | -0.7 % | 2,490 ms | -0.8 % | 768.6 MiB | +0.1 % | 293.8 MiB | +0.6 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.399 ms | -0.0 % | 0.626 ms | +0.5 % | 39.4 KiB | +0.2 % | 71.5 MiB | +0.3 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.2 % | 52.4 ms | -0.0 % | 11.6 MiB | +0.3 % | 77.3 MiB | -5.5 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.9 ms | +2.1 % | 141 ms | -0.6 % | 33.1 MiB | +0.5 % | 108.8 MiB | +7.6 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | +0.2 % | 87.2 ms | +0.0 % | 40.7 MiB | -0.0 % | 86.4 MiB | +1.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.66 ms | -0.9 % | 21.1 ms | +0.8 % | 6.0 MiB | +0.1 % | 76.9 MiB | +1.6 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.1 ms | +0.0 % | 98.9 ms | +0.4 % | 29.6 MiB | -0.0 % | 78.3 MiB | +1.5 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.01 ms | -0.1 % | 20.4 ms | +1.8 % | 5.3 MiB | -0.0 % | 74.2 MiB | -0.1 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.5 ms | +0.0 % | 50.5 ms | -0.5 % | 31.8 MiB | +0.0 % | 82.9 MiB | +10.4 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.3 % | 55.7 ms | -1.3 % | 31.9 MiB | +0.0 % | 90.6 MiB | +0.0 % | **0.94** |  |
| FlatScan | columnarDrain | 130 ms | -0.8 % | 869 ms | +0.1 % | 541.2 MiB | -0.0 % | 408.7 MiB | -5.8 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 252 ms | -0.8 % | 1,032 ms | -0.8 % | 609.5 MiB | +0.1 % | 420.0 MiB | +5.3 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 380 ms | -1.0 % | 1,070 ms | -2.4 % | 291.5 MiB | +0.1 % | 937.8 MiB | -47.0 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 30.4 ms | -2.8 % | 132 ms | -3.3 % | 95.9 MiB | -0.0 % | 194.0 MiB | +3.8 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.1 ms | -0.2 % | 278 ms | -0.6 % | 99.3 MiB | +0.0 % | 215.6 MiB | -0.8 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 97.1 ms | -2.6 % | 605 ms | -1.5 % | 74.3 MiB | -0.0 % | 207.3 MiB | -4.7 % | 0.80 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 194 ms | -1.4 % | 1,227 ms | -0.8 % | 170.7 MiB | -0.1 % | 247.9 MiB | -2.0 % | 0.79 |  |
| MixedRead | hardwoodColumnIdCity | 12.2 ms |  | 62.5 ms |  | 32.4 MiB |  | 86.9 MiB |  | **0.82** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19.7 ms |  | 77.7 ms |  | 44.2 MiB |  | 97.7 MiB |  | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 26.1 ms | +1.6 % | 170 ms | +2.7 % | 101.5 MiB | +0.0 % | 107.4 MiB | -4.2 % | 0.70 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.7 ms | -0.4 % | 175 ms | -1.0 % | 120.6 MiB | -0.0 % | 124.8 MiB | +8.5 % | **0.92** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +0.1 % | 90 ms | -0.8 % | 29.7 MiB | +0.1 % | 100.7 MiB | -0.4 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 ms | +0.0 % | 95.4 ms | +0.8 % | 29.4 MiB | +0.0 % | 92.9 MiB | -6.0 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | -0.0 % | 232 ms | -1.6 % | 82.6 MiB | -0.5 % | 107.0 MiB | -1.8 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.7 ms | +0.4 % | 205 ms | +1.4 % | 82.7 MiB | -0.1 % | 129.8 MiB | +2.5 % | **0.95** |  |
| NarrowScan | hardwoodColumnar | 91.9 ms | +0.1 % | 536 ms | +0.2 % | 268.2 MiB | -0.1 % | 179.7 MiB | +12.3 % | 0.64 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | -0.3 % | 570 ms | -0.3 % | 80.6 MiB | +0.1 % | 235.6 MiB | -6.4 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,489 ms | -0.7 % | 18,500 ms | -0.1 % | 6.2 GiB | -0.0 % | 231.9 MiB | -4.0 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 371 ms | -5.2 % | 833 ms | -3.8 % | 308.2 MiB | -0.1 % | 826.1 MiB | +7.3 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 391 ms | -5.9 % | 863 ms | -1.1 % | 255.7 MiB | +0.2 % | 691.1 MiB | +1.0 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.1 ms |  | 331 ms |  | 126.7 MiB |  | 86.0 MiB |  | **0.84** |  |
| NullableScan | hardwoodColumns[50] | 44.9 ms |  | 247 ms |  | 123.8 MiB |  | 129.4 MiB |  | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,305 ms | -0.2 % | 2,515 ms | -0.2 % | 1.1 GiB | -0.0 % | 144.9 MiB | -0.5 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 491 ms | -0.3 % | 3,570 ms | -0.3 % | 1.1 GiB | +0.0 % | 811.4 MiB | -6.3 % | 0.01 | not settled |
| S3Scan | hardwoodFixedSizeBloomLookup | 310 ms | -0.1 % | 108 ms | -8.5 % | 21.6 MiB | -0.2 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 111 ms | -0.9 % | 58 ms | +8.8 % | 7.2 MiB | -0.3 % | 74.1 MiB | +0.0 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 504 ms | +0.2 % | 1,110 ms | +4.1 % | 467.4 MiB | -0.2 % | 192.1 MiB | -1.0 % | 0.23 |  |
| S3Scan | hardwoodProjectedScan | 177 ms | +1.2 % | 290 ms | +5.5 % | 105.7 MiB | +0.2 % | 145.1 MiB | +14.2 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 250 ms | +2.9 % | 644 ms | -6.9 % | 316.1 MiB | +0.0 % | 300.5 MiB | -0.2 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 310 ms | +0.0 % | 320 ms | -3.8 % | 39.7 MiB | -0.0 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.2 ms | -0.7 % | 71.7 ms | -1.8 % | 27.6 MiB | +0.0 % | 82.9 MiB | -1.1 % | 0.62 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 ms | -0.5 % | 86.5 ms | -0.3 % | 21.8 MiB | -0.2 % | 88.4 MiB | +10.8 % | **0.82** |  |
| WideScan | hardwoodColumnar | 348 ms | -1.3 % | 583 ms | +0.0 % | 223.0 MiB | -0.0 % | 539.6 MiB | +5.0 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 263 ms | -3.1 % | 1,180 ms | -6.0 % | 132.1 MiB | +0.6 % | 387.8 MiB | -7.4 % | 0.56 |  |
| Write | hardwoodColumnar[ZSTD] | 96 ms | -1.2 % | 396 ms | -4.2 % | 80.0 MiB | -1.8 % | 140.1 MiB | -0.8 % | 0.76 |  |
| Write | hardwoodRow[ZSTD] | 231 ms |  | 502 ms |  | 118.2 MiB |  | 152.2 MiB |  | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FlatScanBenchmark.columnarDrain: wall_ms -8.5 % from a8cec26ae to 714f4834f
- **improvement** NestedScanBenchmark.hardwoodRowReaderGeneric: wall_ms -5.1 % from 1ce84bf4b to 664981619
- **improvement** NestedScanBenchmark.hardwoodRowReaderTyped: wall_ms -5.9 % from 1ce84bf4b to 664981619
- **improvement** WriteBenchmark.hardwoodColumnar[ZSTD]: alloc_bytes -1.8 % from 1ce84bf4b to 664981619
