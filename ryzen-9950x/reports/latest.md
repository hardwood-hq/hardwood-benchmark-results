# Nightly 2027-01-01

| | |
|---|---|
| Version | 1.2.0-main67754ea-SNAPSHOT |
| Commit | [67754ea75](https://github.com/hardwood-hq/hardwood/commit/67754ea756e35981fe77729197090646b2d2d755) |
| Run | 2027-01-01T03:00:16+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.7 ms | -0.0 % | 360 ms | +0.3 % | 388.2 MiB | -0.2 % | 188.7 MiB | +4.8 % | **0.94** |  |
| BinaryScan | hardwoodRowStrings | 226 ms | +2.2 % | 576 ms | +0.3 % | 785.1 MiB | -0.1 % | 251.1 MiB | -11.1 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0973 ms | -0.9 % | 0.166 ms | +0.4 % | 38.7 KiB | -2.7 % | 71.8 MiB | -0.1 % | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.25 ms | +2.4 % | 14.6 ms | +0.7 % | 13.9 MiB | +1.7 % | 88.1 MiB | -0.1 % | 0.53 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.9 ms | +2.3 % | 37.7 ms | +1.4 % | 38.0 MiB | -0.1 % | 113.0 MiB | +0.0 % | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 4.88 ms | +0.3 % | 30.6 ms | -0.3 % | 41.9 MiB | -0.0 % | 92.2 MiB | -0.7 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | -0.2 % | 5.07 ms | +0.4 % | 5.9 MiB | -1.6 % | 76.3 MiB | -1.3 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.4 ms | +2.5 % | 31 ms | +0.9 % | 29.3 MiB | -5.0 % | 117.7 MiB | +1.4 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.17 ms | -7.6 % | 5.29 ms | -1.9 % | 6.1 MiB | +0.4 % | 76.6 MiB | -0.2 % | 0.48 |  |
| FixedSizeListScan | columnFast[768] | 2.86 ms | -0.5 % | 14.8 ms | +0.2 % | 31.8 MiB | -0.0 % | 87.7 MiB | -0.4 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.62 ms | +0.7 % | 15.1 ms | -0.6 % | 31.9 MiB | +0.0 % | 85.2 MiB | -2.3 % | **0.96** |  |
| FlatScan | columnarDrain | 29.9 ms | -0.7 % | 323 ms | -0.5 % | 557.6 MiB | -0.1 % | 528.5 MiB | +0.5 % | 0.30 |  |
| FlatScan | hardwoodColumnar | 53.4 ms | -1.9 % | 344 ms | +0.3 % | 624.8 MiB | -0.0 % | 478.2 MiB | +3.5 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 83.9 ms | -0.9 % | 361 ms | -0.9 % | 309.0 MiB | -1.1 % | 560.3 MiB | -5.6 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.05 ms | -0.3 % | 42.3 ms | -0.3 % | 96.7 MiB | -0.0 % | 244.4 MiB | -0.5 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.47 ms | -0.2 % | 72 ms | -0.1 % | 93.6 MiB | -0.0 % | 249.8 MiB | +0.5 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.1 ms | -5.2 % | 163 ms | +5.6 % | 63.6 MiB | -20.4 % | 277.3 MiB | -3.9 % | **0.84** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 25.6 ms | -8.3 % | 263 ms | -1.9 % | 89.5 MiB | -54.8 % | 436.8 MiB | +21.0 % | 0.70 |  |
| HardwoodBuild | verify | 37.4 s | +1.2 % | 359.7 s | +1.3 % |  |  |  |  |  |  |
| MixedRead | hardwoodColumnIdCity | 3 ms | +0.1 % | 22.8 ms | +0.7 % | 32.4 MiB | -0.0 % | 97.0 MiB | -2.1 % | **0.86** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.11 ms | -0.9 % | 27 ms | -6.2 % | 40.0 MiB | +0.1 % | 103.3 MiB | -7.1 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.07 ms | -1.1 % | 63.2 ms | +1.4 % | 98.5 MiB | +0.3 % | 125.8 MiB | -0.2 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 14.7 ms | -2.1 % | 57.4 ms | +1.2 % | 112.2 MiB | +0.3 % | 134.4 MiB | -0.5 % | **0.94** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.41 ms | -1.7 % | 26.7 ms | +0.4 % | 30.2 MiB | -0.6 % | 111.2 MiB | +4.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.18 ms | +0.3 % | 29.5 ms | +0.9 % | 30.4 MiB | -0.4 % | 102.2 MiB | -2.9 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.7 ms | -0.3 % | 82.6 ms | +0.5 % | 81.9 MiB | -0.2 % | 123.2 MiB | +15.9 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 ms | +0.9 % | 71.1 ms | +0.4 % | 82.2 MiB | -0.3 % | 117.3 MiB | -4.5 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.1 ms | -0.2 % | 204 ms | +0.1 % | 270.0 MiB | +0.0 % | 415.9 MiB | +0.2 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 37.4 ms | -11.7 % | 219 ms | -1.3 % | 82.8 MiB | -0.0 % | 272.2 MiB | +17.3 % | **0.84** |  |
| NestedColumnScan | hardwoodColumnReaders | 478 ms | -4.5 % | 5,572 ms | -2.8 % | 6.2 GiB | -0.8 % | 339.8 MiB | -4.6 % | 0.49 |  |
| NestedScan | hardwoodRowReaderGeneric | 96.2 ms | -1.7 % | 238 ms | -4.0 % | 296.5 MiB | -5.9 % | 330.1 MiB | -19.0 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 88 ms | -3.8 % | 230 ms | -1.9 % | 243.5 MiB | -7.0 % | 319.5 MiB | -19.5 % | **0.98** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.2 % | 104 ms | +0.1 % | 130.4 MiB | -0.0 % | 110.6 MiB | +1.4 % | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12 ms | -0.9 % | 80.5 ms | +0.6 % | 126.2 MiB | -0.0 % | 157.0 MiB | +7.3 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 272 ms | -0.4 % | 648 ms | -0.6 % | 1.1 GiB | -0.0 % | 153.1 MiB | -0.6 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.8 ms | +0.0 % | 1,186 ms | +0.0 % | 1.2 GiB | -0.0 % | 621.1 MiB | -0.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | -0.1 % | 30 ms | +9.1 % | 21.5 MiB | -0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82 ms | +0.0 % | 22.3 ms | +0.0 % | 7.1 MiB | -0.0 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 164 ms | +0.1 % | 266 ms | +6.9 % | 476.6 MiB | +0.3 % | 216.9 MiB | -0.1 % | 0.17 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | -0.0 % | 70 ms | +5.0 % | 105.9 MiB | -0.1 % | 136.2 MiB | +3.5 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms | -0.0 % | 199 ms | +0.6 % | 339.9 MiB | -0.0 % | 370.1 MiB | -5.9 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms | +0.0 % | 88 ms | +4.8 % | 39.7 MiB | -0.0 % | 82.4 MiB | -0.5 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.3 ms | -0.8 % | 268 ms | -0.9 % | 57.5 MiB | -1.7 % | 140.3 MiB | -23.9 % | 0.17 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.2 % | 21.4 ms | -0.7 % | 27.7 MiB | -0.1 % | 94.3 MiB | -5.2 % | 0.69 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.62 ms | -1.7 % | 23.4 ms | -0.4 % | 23.9 MiB | -0.8 % | 96.9 MiB | -3.4 % | **0.84** |  |
| WideScan | hardwoodColumnar | 55.8 ms | -47.0 % | 174 ms | -19.9 % | 189.9 MiB | -15.4 % | 334.9 MiB | +3.9 % | 0.54 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.1 ms | -0.6 % | 378 ms | +0.0 % | 112.9 MiB | -17.3 % | 433.1 MiB | -0.9 % | 0.64 |  |
| Write | hardwoodColumnar[ZSTD] | 19.8 ms | -2.3 % | 88.8 ms | -1.3 % | 67.4 MiB | -18.0 % | 144.6 MiB | +1.4 % | 0.77 |  |
| Write | hardwoodRow[ZSTD] | 49.3 ms | -0.7 % | 107 ms | -0.9 % | 105.7 MiB | -12.4 % | 445.0 MiB | +141.8 % | **0.84** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **improvement** FilterBenchmark.hardwoodDefault[selective]: alloc_bytes -2.4 % from c56e692d6 to af466e648
- **improvement** FlatScanBenchmark.hardwoodColumnar: wall_ms -7.6 % from 714f4834f to f5aefc0b6
- **improvement** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: alloc_bytes -55.5 % from c56e692d6 to af466e648
