# Nightly 2026-12-29

| | |
|---|---|
| Version | 1.2.0-main4a0a5b0-SNAPSHOT |
| Commit | [4a0a5b08d](https://github.com/hardwood-hq/hardwood/commit/4a0a5b08db7d852b24bfd71b738f14936f100a62) |
| Run | 2026-12-29T03:02:02+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 59 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 220 ms | +0.7 % | 1,632 ms | +0.5 % | 369.9 MiB | +0.1 % | 157.7 MiB | -7.6 % | 0.53 |  |
| BinaryScan | hardwoodRowStrings | 995 ms | -0.7 % | 2,480 ms | -1.2 % | 767.5 MiB | -0.1 % | 281.4 MiB | -3.1 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.404 ms | +0.4 % | 0.634 ms | +0.9 % | 39.7 KiB | -0.0 % | 71.4 MiB | -0.2 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10.2 ms | +0.6 % | 52.3 ms | -0.3 % | 11.6 MiB | +0.2 % | 84.5 MiB | +8.2 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 42.4 ms | -0.3 % | 142 ms | -0.6 % | 32.8 MiB | +0.1 % | 109.1 MiB | +13.5 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.5 ms | -0.2 % | 88.9 ms | +0.2 % | 40.7 MiB | +0.0 % | 84.1 MiB | -1.3 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.78 ms | -1.9 % | 21.2 ms | +0.4 % | 5.9 MiB | -0.3 % | 77.1 MiB | +1.0 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.4 ms | +0.4 % | 100 ms | +0.4 % | 29.6 MiB | +0.0 % | 83.3 MiB | +7.3 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.1 ms | +0.7 % | 19.9 ms | -0.9 % | 5.4 MiB | +0.0 % | 76.6 MiB | +2.9 % | 0.57 |  |
| FixedSizeListScan | columnFast[768] | 12.6 ms | -1.6 % | 52.1 ms | +0.7 % | 31.8 MiB | +0.0 % | 74.4 MiB | -0.9 % | **0.88** |  |
| FixedSizeListScan | rowFast[768] | 19.7 ms | -0.7 % | 56.9 ms | -0.2 % | 31.9 MiB | +0.0 % | 92.1 MiB | +1.1 % | **0.95** |  |
| FlatScan | columnarDrain | 133 ms | -0.2 % | 888 ms | +0.9 % | 541.1 MiB | -0.1 % | 429.2 MiB | +3.1 % | 0.27 |  |
| FlatScan | hardwoodColumnar | 254 ms | -0.7 % | 1,052 ms | +0.5 % | 609.1 MiB | +0.0 % | 422.4 MiB | +7.7 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 394 ms | -0.3 % | 1,130 ms | +1.8 % | 291.6 MiB | +0.1 % | 1.8 GiB | +18.0 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31 ms | -0.9 % | 135 ms | -2.6 % | 95.8 MiB | -0.0 % | 192.1 MiB | +1.9 % | 0.57 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 54.2 ms | -0.2 % | 281 ms | +0.8 % | 99.3 MiB | +0.0 % | 222.8 MiB | +2.1 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 98 ms | -1.0 % | 606 ms | -0.3 % | 75.6 MiB | +0.0 % | 221.3 MiB | -0.5 % | **0.80** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 185 ms | -0.7 % | 1,193 ms | +0.3 % | 178.7 MiB | -0.0 % | 253.3 MiB | -1.0 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 12.3 ms | -0.2 % | 62.3 ms | -0.8 % | 32.4 MiB | +0.0 % | 87.4 MiB | +1.0 % | **0.81** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 19 ms | -0.1 % | 75.8 ms | +0.8 % | 35.2 MiB | -0.1 % | 98.3 MiB | -1.3 % | **0.89** |  |
| MixedRead | hardwoodColumnIdTags | 25.9 ms | +0.9 % | 170 ms | +2.5 % | 101.9 MiB | +0.9 % | 104.4 MiB | -6.2 % | 0.71 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.6 ms | -0.3 % | 171 ms | -0.3 % | 112.4 MiB | +0.1 % | 128.7 MiB | +3.5 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 41.5 ms | -0.0 % | 91.6 ms | +0.4 % | 29.8 MiB | +0.0 % | 91.2 MiB | -1.6 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 37 ms | +0.2 % | 97.4 ms | +0.3 % | 29.4 MiB | -0.1 % | 97.4 MiB | -3.5 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 131 ms | +0.1 % | 232 ms | +0.5 % | 82.5 MiB | +0.2 % | 103.1 MiB | -4.4 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.6 ms | +0.2 % | 204 ms | +1.4 % | 82.6 MiB | +0.6 % | 126.8 MiB | +2.7 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 97.5 ms | +2.8 % | 547 ms | +1.2 % | 268.6 MiB | -0.0 % | 163.6 MiB | +4.3 % | 0.67 |  |
| NarrowScan | hardwoodRowReaderIndexed | 172 ms | -0.2 % | 573 ms | -0.9 % | 80.6 MiB | -0.1 % | 219.6 MiB | -0.5 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,518 ms | +0.4 % | 18,810 ms | +0.8 % | 6.2 GiB | +0.1 % | 225.4 MiB | -2.8 % | 0.34 |  |
| NestedScan | hardwoodRowReaderGeneric | 374 ms | +0.2 % | 853 ms | -0.4 % | 308.2 MiB | -0.1 % | 762.1 MiB | +5.5 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 333 ms | -0.2 % | 780 ms | -1.0 % | 255.4 MiB | -0.1 % | 417.1 MiB | -27.3 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 48.6 ms | -0.3 % | 332 ms | -0.4 % | 126.8 MiB | +0.0 % | 87.5 MiB | +1.2 % | **0.83** |  |
| NullableScan | hardwoodColumns[50] | 45 ms | +0.2 % | 247 ms | +0.2 % | 123.8 MiB | +0.0 % | 122.0 MiB | +0.1 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 1,312 ms | +0.2 % | 2,510 ms | -0.6 % | 1.1 GiB | -0.0 % | 143.4 MiB | -1.1 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 490 ms | -0.6 % | 3,570 ms | -0.3 % | 1.1 GiB | +0.0 % | 706.1 MiB | -11.0 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 287 ms | +0.1 % | 110 ms | -10.2 % | 21.6 MiB | -0.2 % |  |  | 0.02 |  |
| S3Scan | hardwoodLargeBloomLookup | 95.5 ms | -0.2 % | 63.6 ms | +3.7 % | 7.1 MiB | -0.1 % |  |  | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 365 ms | -0.4 % | 1,060 ms | -4.2 % | 467.1 MiB | +0.1 % | 191.6 MiB | +4.5 % | 0.32 |  |
| S3Scan | hardwoodProjectedScan | 154 ms | -0.5 % | 256 ms | +1.7 % | 104.7 MiB | +0.1 % | 164.6 MiB | +16.1 % | 0.17 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 194 ms | +0.9 % | 712 ms | +0.9 % | 370.7 MiB | +0.1 % | 326.1 MiB | -3.7 % | 0.14 |  |
| S3Scan | hardwoodWideFilteredScan | 274 ms | +0.4 % | 345 ms | -4.2 % | 39.7 MiB | -0.0 % |  |  | 0.07 |  |
| ScatteredFilter | hardwoodColumns | 122 ms | -2.4 % | 933 ms | -1.9 % | 27.2 MiB | +0.3 % | 97.6 MiB | -12.8 % | 0.15 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.5 ms | +1.5 % | 72.5 ms | -0.2 % | 26.3 MiB | +0.0 % | 86.4 MiB | -2.1 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 28.1 ms | +0.9 % | 88.3 ms | +0.6 % | 21.9 MiB | +0.4 % | 80.8 MiB | -11.8 % | **0.82** |  |
| WideScan | hardwoodColumnar | 362 ms | +0.3 % | 613 ms | +1.7 % | 224.9 MiB | -0.2 % | 525.1 MiB | +5.6 % | 0.77 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 249 ms | -1.3 % | 1,175 ms | +0.0 % | 133.2 MiB | +0.1 % | 412.2 MiB | -1.8 % | 0.62 |  |
| Write | hardwoodColumnar[ZSTD] | 94.7 ms | -0.4 % | 396 ms | -1.1 % | 80.2 MiB | +0.2 % | 135.0 MiB | -3.1 % | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 223 ms | -0.6 % | 486 ms | -0.8 % | 118.6 MiB | +0.1 % | 154.7 MiB | +6.0 % | **0.87** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
