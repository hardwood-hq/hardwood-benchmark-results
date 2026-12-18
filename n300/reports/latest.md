# Nightly 2026-12-18

| | |
|---|---|
| Version | 1.1.0-mainbbed492-SNAPSHOT |
| Commit | [bbed492ec](https://github.com/hardwood-hq/hardwood/commit/bbed492ec4b8f127ee4d53ee380dbfb54d9e24fd) |
| Run | 2026-12-18T03:02:11+0100 |
| Machine | n300 ([md02f92f9f202](../machine-epochs/md02f92f9f202.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 217 ms | -0.4 % | 1,614 ms | -0.7 % | 369.4 MiB | -0.1 % | 164.7 MiB | +1.9 % | 0.54 |  |
| BinaryScan | hardwoodRowStrings | 1,000 ms | -0.6 % | 2,510 ms | +0.6 % | 768.4 MiB | +0.1 % | 286.3 MiB | -1.4 % | **0.96** |  |
| BloomFilter | hardwoodBloom[absent] | 0.395 ms | -0.9 % | 0.615 ms | -1.5 % | 39.3 KiB | -0.1 % | 71.3 MiB | -0.1 % | 0.66 |  |
| DictionaryFilter | hardwoodRowIn | 10 ms | -1.0 % | 52.1 ms | -1.2 % | 11.5 MiB | -1.0 % | 82.0 MiB | +0.2 % | 0.40 |  |
| DictionaryFilter | hardwoodRowLtWide | 43.7 ms | +0.9 % | 141 ms | -1.2 % | 32.9 MiB | +0.3 % | 99.1 MiB | -2.9 % | 0.29 |  |
| Filter | hardwoodDefault[matchAll] | 17.4 ms | +0.1 % | 87.2 ms | +0.0 % | 40.7 MiB | -0.0 % | 86.3 MiB | -1.3 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 4.69 ms | +0.8 % | 20.5 ms | -1.6 % | 6.0 MiB | -0.1 % | 77.2 MiB | +3.0 % | 0.36 |  |
| Filter | hardwoodRowReader[matchAll] | 37.2 ms | +2.1 % | 98.5 ms | +2.5 % | 29.6 MiB | +0.0 % | 77.1 MiB | -1.9 % | **0.92** |  |
| Filter | hardwoodRowReader[selective] | 6.02 ms | -0.2 % | 20.1 ms | -1.2 % | 5.3 MiB | -0.1 % | 74.3 MiB | -0.2 % | 0.56 |  |
| FixedSizeListScan | columnFast[768] | 12.4 ms | -0.4 % | 50.4 ms | -0.2 % | 31.8 MiB | -0.0 % | 90.1 MiB | +20.1 % | **0.87** |  |
| FixedSizeListScan | rowFast[768] | 19.6 ms | -0.2 % | 55.2 ms | -1.6 % | 31.9 MiB | -0.0 % | 92.6 MiB | +3.3 % | **0.95** |  |
| FlatScan | columnarDrain | 132 ms | -4.2 % | 866 ms | -1.7 % | 541.3 MiB | +0.0 % | 473.5 MiB | +7.5 % | 0.26 |  |
| FlatScan | hardwoodColumnar | 251 ms | -5.6 % | 1,030 ms | -2.8 % | 608.6 MiB | -0.0 % | 411.0 MiB | +3.8 % | **0.87** |  |
| FlatScan | hardwoodRowReaderIndexed | 381 ms | -11.7 % | 1,087 ms | -5.2 % | 290.8 MiB | -1.4 % | 1.9 GiB | +23.5 % | **0.91** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 31.1 ms | -1.7 % | 137 ms | -0.2 % | 95.9 MiB | -0.0 % | 187.5 MiB | +2.6 % | 0.56 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 53.9 ms | -0.8 % | 278 ms | -0.8 % | 99.3 MiB | +0.0 % | 221.9 MiB | +2.1 % | 0.35 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 99.2 ms | -1.5 % | 615 ms | -1.1 % | 74.3 MiB | +0.0 % | 209.8 MiB | -7.7 % | 0.79 |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 195 ms | -1.3 % | 1,225 ms | -0.9 % | 170.8 MiB | +0.0 % | 253.3 MiB | -0.2 % | 0.79 |  |
| MixedRead | hardwoodColumnIdCity | 12.7 ms | -0.2 % | 63.6 ms | -0.7 % | 32.4 MiB | -0.0 % | 87.9 MiB | +2.9 % | **0.81** | not settled |
| MixedRead | hardwoodColumnIdCityFiltered | 20.2 ms | +0.2 % | 85.2 ms | +0.7 % | 44.2 MiB | +0.0 % | 97.6 MiB | +1.8 % | **0.88** |  |
| MixedRead | hardwoodColumnIdTags | 26.2 ms | +3.2 % | 169 ms | +2.3 % | 101.1 MiB | +0.2 % | 113.1 MiB | +4.3 % | 0.69 |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 59.8 ms | -0.2 % | 177 ms | +0.1 % | 120.6 MiB | -0.1 % | 117.9 MiB | +2.9 % | **0.93** |  |
| MixedRead | hardwoodRowIdCity | 39.9 ms | +0.1 % | 91.2 ms | +0.4 % | 29.6 MiB | +0.1 % | 101.1 MiB | -1.2 % | **0.96** |  |
| MixedRead | hardwoodRowIdCityFiltered | 36.5 ms | +0.1 % | 94.3 ms | +0.4 % | 29.4 MiB | +0.2 % | 98.9 MiB | -0.9 % | **0.94** |  |
| MixedRead | hardwoodRowIdTags | 134 ms | +0.0 % | 239 ms | +1.1 % | 82.9 MiB | -0.2 % | 103.6 MiB | -4.4 % | **0.97** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 97.2 ms | -0.0 % | 211 ms | +5.5 % | 82.7 MiB | -0.5 % | 131.5 MiB | +3.7 % | **0.96** |  |
| NarrowScan | hardwoodColumnar | 91.3 ms | -3.2 % | 535 ms | -0.2 % | 268.6 MiB | -0.0 % | 166.7 MiB | -5.1 % | 0.65 |  |
| NarrowScan | hardwoodRowReaderIndexed | 169 ms | +0.5 % | 570 ms | +0.3 % | 80.3 MiB | -0.4 % | 251.7 MiB | +17.0 % | **0.87** |  |
| NestedColumnScan | hardwoodColumnReaders | 2,507 ms | -7.1 % | 18,570 ms | -1.2 % | 6.2 GiB | -0.2 % | 236.3 MiB | +2.5 % | 0.33 |  |
| NestedScan | hardwoodRowReaderGeneric | 394 ms | -3.5 % | 870 ms | -2.4 % | 308.2 MiB | -0.4 % | 770.1 MiB | +6.5 % | **0.96** |  |
| NestedScan | hardwoodRowReaderTyped | 416 ms | -2.8 % | 900 ms | +0.4 % | 255.5 MiB | -0.4 % | 684.1 MiB | -5.8 % | **0.96** |  |
| NullableScan | hardwoodColumns[10] | 52.3 ms | +0.1 % | 362 ms | +0.3 % | 126.8 MiB | +0.1 % | 86.3 MiB | -1.5 % | 0.75 |  |
| NullableScan | hardwoodColumns[50] | 44.9 ms | -0.7 % | 273 ms | -0.6 % | 123.7 MiB | -0.0 % | 111.0 MiB | +6.2 % | **0.90** | not settled |
| OneBrc | hardwoodColumnIds | 1,313 ms | +0.3 % | 2,522 ms | +0.0 % | 1.1 GiB | +0.0 % | 146.7 MiB | +2.0 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 492 ms | -0.2 % | 3,559 ms | -0.5 % | 1.1 GiB | +0.0 % | 738.1 MiB | -14.7 % | 0.01 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 311 ms | -0.0 % | 118 ms | -21.7 % | 21.6 MiB | -0.0 % | 73.6 MiB | -0.3 % | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 112 ms | +1.0 % | 53.3 ms | +0.0 % | 7.2 MiB | +0.5 % | 73.6 MiB | -0.3 % | 0.03 |  |
| S3Scan | hardwoodMultiFileScan | 453 ms | -5.9 % | 1,137 ms | +5.2 % | 468.9 MiB | +0.1 % | 196.1 MiB | +3.4 % | 0.26 |  |
| S3Scan | hardwoodProjectedScan | 175 ms | +0.4 % | 275 ms | +0.0 % | 105.5 MiB | -0.1 % | 119.7 MiB | -5.1 % | 0.15 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 243 ms | -0.9 % | 692 ms | +0.9 % | 316.0 MiB | -0.0 % | 286.4 MiB | -12.6 % | 0.11 |  |
| S3Scan | hardwoodWideFilteredScan | 310 ms | +0.4 % | 302 ms | -9.0 % | 39.7 MiB | +0.0 % |  |  | 0.06 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 14.3 ms | +0.0 % | 73.1 ms | -0.8 % | 27.6 MiB | -0.0 % | 81.1 MiB | -3.6 % | 0.61 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 27.5 ms | -0.5 % | 89.2 ms | +2.5 % | 21.8 MiB | -0.3 % | 78.7 MiB | -1.4 % | **0.82** |  |
| WideScan | hardwoodColumnar | 353 ms | +0.1 % | 587 ms | -0.6 % | 222.9 MiB | -0.3 % | 527.8 MiB | -1.9 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 273 ms |  | 1,332 ms |  | 131.3 MiB |  | 415.9 MiB |  | 0.62 | not settled |
| Write | hardwoodColumnar[ZSTD] | 102 ms | -2.3 % | 408 ms | -0.1 % | 81.6 MiB | +0.1 % | 141.3 MiB | +0.3 % | 0.74 |  |
| Write | hardwoodRow[ZSTD] | 286 ms | +1.1 % | 618 ms | -0.8 % | 119.7 MiB | -0.0 % |  |  | **0.88** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **unstable** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: not settled in the last 3 nights (not settled, not settled, not settled), since d2473fae0
- **improvement** FlatScanBenchmark.hardwoodColumnar: wall_ms -8.3 % from 714f4834f to d2473fae0
- **improvement** FlatScanBenchmark.hardwoodRowReaderIndexed: cpu_ms -5.9 % from 714f4834f to 08343e2a0
