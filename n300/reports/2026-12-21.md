# Nightly 2026-12-21

| | |
|---|---|
| Version | 1.1.0-main1ce84bf-SNAPSHOT |
| Commit | [1ce84bf4b](https://github.com/hardwood-hq/hardwood/commit/1ce84bf4be332cbcb91d21f139597ad283a1d74c) |
| Run | 2026-12-21T03:01:15+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 220 ms | +0.4 % | 1,634 ms | +0.1 % | 370.1 MiB | +0.2 % | 163.3 MiB | +0.9 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,001 ms | -0.1 % | 2,510 ms | +0.0 % | 767.8 MiB | +0.0 % | 255.1 MiB | -12.7 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.398 ms | -0.2 % | 0.625 ms | +0.3 % | 39.3 KiB | +0.1 % | 71.5 MiB | +0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.1 ms | +0.1 % | 52.9 ms | +1.0 % | 11.6 MiB | +0.8 % | 78.1 MiB | -4.7 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.9 ms | -0.1 % | 139 ms | -2.4 % | 33.1 MiB | +0.6 % | 101.6 MiB | +2.5 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | +0.2 % | 86.9 ms | -0.3 % | 40.7 MiB | +0.0 % | 84.8 MiB | -0.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.82 ms | +2.7 % | 21.2 ms | +1.4 % | 6.0 MiB | -0.1 % | 75.7 MiB | +0.3 % | 0.35 |  |
| Filter | hardwoodRowReader[matchAll] | 37.1 ms | -0.1 % | 98.9 ms | +0.4 % | 29.6 MiB | -0.0 % | 75.6 MiB | -5.2 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.08 ms | +1.1 % | 20.1 ms | +0.0 % | 5.4 MiB | +0.1 % | 73.9 MiB | -0.7 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | +1.0 % | 52.3 ms | +3.0 % | 31.8 MiB | +0.0 % | 74.2 MiB | -1.3 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.8 ms | +0.2 % | 56.7 ms | +1.0 % | 31.9 MiB | -0.0 % | 80.5 MiB | -11.6 % | **0.94** |  |
| FlatScan | columnarDrain | 131 ms | -0.4 % | 868 ms | +0.0 % | 541.4 MiB | +0.0 % | 446.2 MiB | +4.9 % | 0.28 |  |
| FlatScan | hardwoodColumnar | 253 ms | -0.2 % | 1,045 ms | +1.0 % | 609.0 MiB | +0.0 % | 391.3 MiB | -1.9 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 383 ms | -3.4 % | 1,103 ms | +0.6 % | 291.3 MiB | -0.4 % | 1.7 GiB | +88.0 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.4 ms | +0.6 % | 137 ms | +0.9 % | 95.9 MiB | +0.0 % | 183.2 MiB | -2.0 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | -0.1 % | 279 ms | +0.2 % | 99.3 MiB | -0.0 % | 219.5 MiB | +1.0 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.8 ms | +0.1 % | 618 ms | +0.6 % | 74.3 MiB | -0.1 % | 224.5 MiB | +3.2 % | 0.78 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 198 ms | +0.4 % | 1,237 ms | +0.0 % | 170.5 MiB | -0.2 % | 246.2 MiB | -2.8 % | 0.78 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | +0.0 % | 63.8 ms | -0.9 % | 32.4 MiB | -0.0 % | 85.4 MiB | -0.5 % | **0.81** | not settled |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 ms | +0.2 % | 83.8 ms | -0.9 % | 44.2 MiB | +0.0 % | 97.6 MiB | +0.0 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 26 ms | +1.1 % | 168 ms | +1.5 % | 101.1 MiB | -0.4 % | 108.4 MiB | -3.4 % | 0.71 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.3 ms | -1.1 % | 174 ms | -1.7 % | 120.5 MiB | -0.1 % | 116.5 MiB | +1.2 % | **0.93** | bimodal |
| MixedRead | hardwoodRowIdCity | 39.8 ms | -0.1 % | 90.4 ms | -0.4 % | 29.6 MiB | +0.1 % | 101.1 MiB | +0.0 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.4 ms | -0.1 % | 95.4 ms | +1.1 % | 29.4 MiB | -0.1 % | 98.1 MiB | -2.4 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | +0.2 % | 235 ms | -0.5 % | 82.2 MiB | -1.0 % | 104.0 MiB | -4.6 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.3 ms | -0.0 % | 201 ms | -0.5 % | 83.0 MiB | +0.4 % | 108.8 MiB | -14.1 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 92.7 ms | +1.0 % | 537 ms | +0.5 % | 268.6 MiB | +0.0 % | 181.2 MiB | +13.2 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 171 ms | +1.1 % | 573 ms | +0.6 % | 80.6 MiB | +0.1 % | 252.6 MiB | +10.0 % | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,505 ms | -0.1 % | 18,460 ms | -0.6 % | 6.2 GiB | -0.0 % | 246.6 MiB | +2.3 % | 0.34 |  |
| NestedScan | hardwoodRowReaderGeneric | 391 ms | -0.1 % | 860 ms | -1.1 % | 308.5 MiB | -0.0 % | 844.1 MiB | +9.6 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 416 ms | +0.1 % | 890 ms | +1.9 % | 255.3 MiB | -0.1 % | 677.1 MiB | -5.0 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 49.1 ms | -6.1 % | 334 ms | -7.0 % | 126.7 MiB | -0.0 % | 92.1 MiB | +5.1 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45.2 ms | +0.0 % | 250 ms | -9.2 % | 123.8 MiB | +0.1 % | 115.6 MiB | +10.7 % | **0.90** | not settled |
| OneBrc | hardwoodColumnIds | 1,320 ms | +1.0 % | 2,538 ms | +0.7 % | 1.1 GiB | +0.0 % | 147.0 MiB | +1.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 491 ms | -0.3 % | 3,582 ms | +0.5 % | 1.1 GiB | -0.0 % | 866.4 MiB | -1.2 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 309 ms | -0.6 % | 110 ms | -20.0 % | 21.6 MiB | -0.2 % | 73.4 MiB | -0.3 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | -0.3 % | 60 ms | +12.5 % | 7.2 MiB | +0.1 % | 74.1 MiB | +0.1 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 528 ms | +10.4 % | 1,053 ms | -1.3 % | 468.2 MiB | -0.0 % | 197.1 MiB | +1.6 % | 0.22 |  |
| S3Scan | hardwoodProjectedScan | 174 ms | -0.5 % | 263 ms | -4.2 % | 105.6 MiB | +0.2 % | 127.1 MiB | -4.0 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 244 ms | +0.5 % | 728 ms | +5.2 % | 316.1 MiB | +0.0 % | 293.3 MiB | -8.1 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 307 ms | -0.8 % | 420 ms | +29.2 % | 39.8 MiB | +0.3 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.6 ms | +2.1 % | 74.3 ms | +1.8 % | 27.6 MiB | +0.0 % | 83.9 MiB | -0.1 % | 0.60 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.3 ms | -0.5 % | 86.5 ms | -0.6 % | 21.9 MiB | -0.0 % | 82.5 MiB | +4.9 % | **0.82** |  |
| WideScan | hardwoodColumnar | 356 ms | +0.9 % | 587 ms | +0.6 % | 223.2 MiB | +0.1 % | 509.8 MiB | -3.4 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 271 ms | +0.0 % | 1,248 ms | -1.2 % | 131.5 MiB | +0.2 % | 418.9 MiB | +1.1 % | 0.59 |  |
| Write | hardwoodColumnar[ZSTD] | 97.4 ms | +0.4 % | 414 ms | +1.6 % | 81.4 MiB | +0.0 % | 139.4 MiB | -1.6 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 237 ms |  | 520 ms |  | 119.7 MiB |  |  |  | **0.89** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
