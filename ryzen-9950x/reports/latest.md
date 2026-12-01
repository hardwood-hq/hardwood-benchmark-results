# Nightly 2026-12-01

Analysis failed: recorded, but no change points were looked for (see the night's log on the machine).

| | |
|---|---|
| Version | 1.1.0-main0aa8440-SNAPSHOT |
| Commit | [0aa844047](https://github.com/hardwood-hq/hardwood/commit/0aa844047c7358cd57579ce2b22e97e7c3016d85) |
| Run | 2026-12-01T18:02:20+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 41 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.4 ms |  | 356 ms |  | 388.4 MiB |  | 168.6 MiB |  | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 224 ms |  | 582 ms |  | 785.7 MiB |  | 286.8 MiB |  | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0973 ms |  | 0.166 ms |  | 39.4 KiB |  | 71.8 MiB |  | 0.62 |  |
| DictionaryFilter | hardwoodRowIn | 2.35 ms |  | 14.9 ms |  | 14.3 MiB |  | 91.1 MiB |  | 0.56 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.8 ms |  | 37.1 ms |  | 38.1 MiB |  | 113.4 MiB |  | 0.30 |  |
| Filter | hardwoodDefault[matchAll] | 4.87 ms |  | 30.8 ms |  | 42.0 MiB |  | 94.4 MiB |  | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.14 ms |  | 5.29 ms |  | 6.8 MiB |  | 77.3 MiB |  | 0.45 | bimodal |
| Filter | hardwoodRowReader[matchAll] | 8.19 ms |  | 30.6 ms |  | 30.8 MiB |  | 111.2 MiB |  | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.28 ms |  | 5.34 ms |  | 6.0 MiB |  | 76.3 MiB |  | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.85 ms |  | 14.5 ms |  | 31.8 MiB |  | 87.7 MiB |  | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.57 ms |  | 15 ms |  | 31.9 MiB |  | 82.3 MiB |  | **0.96** |  |
| FlatScan | columnarDrain | 31.4 ms |  | 325 ms |  | 557.9 MiB |  | 530.0 MiB |  | 0.44 |  |
| FlatScan | hardwoodColumnar | 58.3 ms |  | 341 ms |  | 624.2 MiB |  | 448.7 MiB |  | **0.89** |  |
| FlatScan | hardwoodRowReaderIndexed | 86.7 ms |  | 363 ms |  | 312.7 MiB |  | 856.1 MiB |  | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.18 ms |  | 44.9 ms |  | 98.1 MiB |  | 247.7 MiB |  | 0.73 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.48 ms |  | 71.9 ms |  | 93.7 MiB |  | 246.6 MiB |  | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17.5 ms |  | 173 ms |  | 80.1 MiB |  | 287.5 MiB |  | **0.81** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 30.9 ms |  | 304 ms |  | 202.2 MiB |  | 324.6 MiB |  | 0.72 |  |
| NarrowScan | hardwoodColumnar | 28.1 ms |  | 202 ms |  | 270.1 MiB |  | 418.2 MiB |  | 0.43 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42 ms |  | 221 ms |  | 82.9 MiB |  | 225.7 MiB |  | **0.86** |  |
| NestedColumnScan | hardwoodColumnReaders | 529 ms |  | 5,538 ms |  | 6.1 GiB |  | 304.8 MiB |  | 0.53 |  |
| NestedScan | hardwoodRowReaderTyped | 42.1 ms |  | 125 ms |  | 183.7 MiB |  | 348.0 MiB |  | **0.95** |  |
| NullableScan | hardwoodColumns[10] | 12.5 ms |  | 109 ms |  | 130.6 MiB |  | 109.7 MiB |  | **0.90** |  |
| NullableScan | hardwoodColumns[50] | 12 ms |  | 86.4 ms |  | 126.3 MiB |  | 149.1 MiB |  | **0.90** |  |
| OneBrc | hardwoodColumnIds | 279 ms |  | 657 ms |  | 1.1 GiB |  | 153.6 MiB |  | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.5 ms |  | 1,181 ms |  | 1.2 GiB |  | 1.1 GiB |  | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 270 ms |  | 30 ms |  | 21.6 MiB |  |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 85 ms |  | 22.5 ms |  | 7.1 MiB |  |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 181 ms |  | 245 ms |  | 475.9 MiB |  | 199.9 MiB |  | 0.16 |  |
| S3Scan | hardwoodProjectedScan | 115 ms |  | 63.3 ms |  | 106.1 MiB |  | 136.5 MiB |  | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 123 ms |  | 204 ms |  | 340.1 MiB |  | 398.7 MiB |  | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 212 ms |  | 74 ms |  | 39.7 MiB |  | 83.6 MiB |  | 0.03 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.4 ms |  | 21.6 ms |  | 28.8 MiB |  | 89.5 MiB |  | 0.73 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.73 ms |  | 23.1 ms |  | 24.3 MiB |  | 94.7 MiB |  | **0.84** |  |
| WideScan | hardwoodColumnar | 102 ms |  | 210 ms |  | 227.3 MiB |  | 292.7 MiB |  | 0.76 |  |
| Write | hardwoodColumnar[ZSTD] | 20.5 ms |  | 94.9 ms |  | 83.8 MiB |  | 143.8 MiB |  | 0.75 |  |
| Write | hardwoodRow[ZSTD] | 55.6 ms |  | 123 ms |  | 122.2 MiB |  | 161.2 MiB |  | **0.86** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
