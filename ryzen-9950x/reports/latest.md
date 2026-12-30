# Nightly 2026-12-30

| | |
|---|---|
| Version | 1.2.0-mainc56e692-SNAPSHOT |
| Commit | [c56e692d6](https://github.com/hardwood-hq/hardwood/commit/c56e692d61fb2fcb14fad16b62409c0197b7a1e0) |
| Run | 2026-12-30T14:33:27+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 55 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | -0.3 % | 359 ms | -0.2 % | 388.5 MiB | -0.1 % | 168.6 MiB | -6.3 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | +0.2 % | 572 ms | +0.0 % | 784.2 MiB | -0.2 % | 276.9 MiB | -2.4 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0975 ms | -0.7 % | 0.165 ms | -0.6 % | 39.2 KiB | -1.7 % | 72.2 MiB | +0.4 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.18 ms | -0.9 % | 14.4 ms | -1.2 % | 13.6 MiB | -1.0 % | 92.4 MiB | +1.8 % | 0.51 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.8 ms | +1.0 % | 38.2 ms | +1.4 % | 38.0 MiB | -0.2 % | 112.9 MiB | -1.2 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms | +0.1 % | 30.8 ms | +0.6 % | 41.9 MiB | +0.0 % | 92.5 MiB | -4.0 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | +0.0 % | 5.07 ms | +0.4 % | 6.0 MiB | +0.4 % | 77.1 MiB | -0.7 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.09 ms | -1.4 % | 30.6 ms | -0.3 % | 29.3 MiB | -5.0 % | 75.7 MiB | -35.8 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.19 ms | -6.3 % | 5.3 ms | -0.4 % | 6.0 MiB | +0.6 % | 75.8 MiB | -0.5 % | 0.47 |  |
| FixedSizeListScan | columnFast[768] | 2.88 ms | -0.0 % | 14.8 ms | -1.0 % | 31.8 MiB | -0.0 % | 88.5 MiB | -0.9 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.6 ms | +0.0 % | 15 ms | -1.2 % | 31.9 MiB | +0.0 % | 85.1 MiB | -0.1 % | **0.96** |  |
| FlatScan | columnarDrain | 30 ms | -0.6 % | 324 ms | -0.5 % | 557.9 MiB | +0.0 % | 529.3 MiB | +0.7 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.2 ms | -0.5 % | 344 ms | +0.3 % | 624.7 MiB | -0.1 % | 458.5 MiB | -0.7 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 84.5 ms | -0.6 % | 362 ms | -0.7 % | 309.7 MiB | -1.0 % | 627.8 MiB | +4.0 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.1 ms | +0.6 % | 42.7 ms | +1.2 % | 96.7 MiB | -0.0 % | 246.9 MiB | +1.7 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.51 ms | +0.1 % | 72.2 ms | +0.0 % | 93.6 MiB | +0.0 % | 249.4 MiB | +0.3 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 16.3 ms | -4.2 % | 163 ms | +5.9 % | 80.8 MiB | +1.0 % | 290.9 MiB | +0.1 % | **0.86** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 27 ms | -3.8 % | 274 ms | +1.5 % | 201.0 MiB | +1.5 % | 338.0 MiB | -5.1 % | 0.73 |  |
| HardwoodBuild | verify | 37.8 s |  | 360.9 s |  |  |  |  |  |  |  |
| MixedRead | hardwoodColumnIdCity | 2.98 ms | -0.8 % | 22.8 ms | +1.5 % | 32.4 MiB | -0.0 % | 97.2 MiB | -2.3 % | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.11 ms | -1.2 % | 27.1 ms | -6.7 % | 40.1 MiB | +0.1 % | 123.7 MiB | -1.3 % | **0.92** |  |
| MixedRead | hardwoodColumnIdTags | 6.08 ms | -1.1 % | 63 ms | +1.5 % | 98.3 MiB | +0.4 % | 122.6 MiB | -4.3 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 15 ms | -0.0 % | 56.9 ms | +0.3 % | 111.7 MiB | -0.1 % | 137.5 MiB | +1.8 % | **0.95** | bimodal |
| MixedRead | hardwoodRowIdCity | 8.44 ms | -1.7 % | 26.8 ms | +0.6 % | 30.2 MiB | -0.6 % | 105.2 MiB | -2.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.01 ms | -1.6 % | 29.5 ms | +0.7 % | 30.3 MiB | -0.5 % | 110.3 MiB | +4.9 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | -0.0 % | 81.5 ms | -0.9 % | 81.8 MiB | -0.3 % | 113.4 MiB | +2.1 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 28.9 ms | -0.2 % | 71.4 ms | +0.8 % | 82.5 MiB | +0.1 % | 105.2 MiB | -18.8 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.2 ms | -0.1 % | 203 ms | -0.4 % | 270.0 MiB | +0.0 % | 378.3 MiB | -14.3 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 37.6 ms | -11.3 % | 219 ms | -1.3 % | 83.0 MiB | +0.0 % | 246.1 MiB | +7.0 % | **0.84** |  |
| NestedColumnScan | hardwoodColumnReaders | 487 ms | -2.9 % | 5,582 ms | -2.8 % | 6.2 GiB | -0.7 % | 336.2 MiB | -7.0 % | 0.54 |  |
| NestedScan | hardwoodRowReaderGeneric | 96.7 ms | -1.9 % | 235 ms | -5.8 % | 297.1 MiB | -5.8 % | 363.7 MiB | -12.2 % | **0.98** |  |
| NestedScan | hardwoodRowReaderTyped | 88.4 ms | -3.6 % | 228 ms | -1.9 % | 243.4 MiB | -7.1 % | 298.7 MiB | -24.8 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms | -0.2 % | 103 ms | -0.4 % | 130.5 MiB | +0.0 % | 105.9 MiB | -3.0 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.1 ms | -0.6 % | 79.4 ms | -1.3 % | 126.2 MiB | -0.0 % | 153.9 MiB | +6.1 % | **0.90** |  |
| OneBrc | hardwoodColumnIds | 280 ms | +2.5 % | 657 ms | +0.9 % | 1.1 GiB | +0.0 % | 152.2 MiB | -0.3 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.7 ms | -0.2 % | 1,187 ms | +0.1 % | 1.2 GiB | -0.0 % | 530.8 MiB | -14.9 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | -0.1 % | 30 ms | +0.0 % | 21.6 MiB | -0.0 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82.2 ms | +0.2 % | 23.1 ms | +3.4 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 165 ms | +0.8 % | 251 ms | +2.3 % | 475.5 MiB | +0.1 % | 217.8 MiB | +1.6 % | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 111 ms | -0.4 % | 65.6 ms | -1.7 % | 105.9 MiB | -0.0 % | 131.6 MiB | -0.8 % | 0.07 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 114 ms | -0.7 % | 199 ms | +0.0 % | 340.1 MiB | +0.0 % | 360.1 MiB | -7.3 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 204 ms | -0.5 % | 72 ms | +0.0 % | 39.9 MiB | +0.4 % | 82.4 MiB | -0.6 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.1 ms | -1.7 % | 267 ms | -1.3 % | 57.7 MiB | -1.3 % | 162.4 MiB | -11.9 % | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.23 ms | -0.0 % | 21.5 ms | -0.0 % | 27.6 MiB | -0.2 % | 104.8 MiB | +5.3 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.65 ms | -1.4 % | 23.6 ms | +2.3 % | 23.9 MiB | -1.0 % | 100.6 MiB | +3.7 % | **0.84** |  |
| WideScan | hardwoodColumnar | 88.8 ms | -15.7 % | 202 ms | -7.1 % | 228.5 MiB | +1.8 % | 346.1 MiB | -0.7 % | 0.72 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65 ms | -0.7 % | 383 ms | +1.8 % | 132.2 MiB | -3.1 % | 406.1 MiB | -3.1 % | 0.63 |  |
| Write | hardwoodColumnar[ZSTD] | 20 ms | -1.1 % | 90.8 ms | +0.7 % | 82.9 MiB | +0.7 % | 141.4 MiB | +0.7 % | 0.78 |  |
| Write | hardwoodRow[ZSTD] | 49.7 ms | -0.2 % | 109 ms | +0.9 % | 121.2 MiB | +0.5 % | 150.0 MiB | -12.3 % | **0.84** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

- **regression** FloatEncodingBenchmark.hardwoodWrite[ZSTD][ALP]: alloc_bytes +1.1 % from 0ad7de0c6 to c56e692d6; side by side alloc_bytes +1.0 %
- **regression** FloatEncodingBenchmark.hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT]: alloc_bytes +1.4 % from 0ad7de0c6 to c56e692d6; side by side alloc_bytes +1.4 %
- **regression** HardwoodBuild.verify: cpu_ms +3.4 % from 5bd56abdc to 8b72a5e4c; side by side cpu_ms +0.4 %
- **improvement** HardwoodBuild.verify: cpu_ms -37.5 %, wall_ms -43.4 % from 02f634a23 to 2f9b5a58e
- **improvement** FilterBenchmark.hardwoodRowReader[matchAll]: alloc_bytes -5.0 % from 0ad7de0c6 to c56e692d6
- **improvement** NarrowScanBenchmark.hardwoodRowReaderIndexed: wall_ms -11.1 % from 0ad7de0c6 to c56e692d6
- **improvement** TimeWindowBenchmark.hardwoodRowFiltered[last25pct]: alloc_bytes -1.1 % from 0ad7de0c6 to c56e692d6
- **improvement** WriteBenchmark.hardwoodColumnarTaxi[ZSTD]: alloc_bytes -2.7 % from 0ad7de0c6 to c56e692d6
