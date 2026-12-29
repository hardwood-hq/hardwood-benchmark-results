# Nightly 2026-12-29

| | |
|---|---|
| Version | 1.2.0-main4a0a5b0-SNAPSHOT |
| Commit | [4a0a5b08d](https://github.com/hardwood-hq/hardwood/commit/4a0a5b08db7d852b24bfd71b738f14936f100a62) |
| Run | 2026-12-29T03:00:15+0100 |
| Machine | ryzen-9950x ([mecc9f7d072ac](../machine-epochs/mecc9f7d072ac.json)) |
| Duration | 52 min |

Each metric against the median of the series' last 5 nights. The caller share is the CPU time of the thread calling the benchmark against wall time; in bold from 0.8, where that thread hardly waits on Hardwood and wall time misses decode changes that CPU time still shows.

| Benchmark | Contender | Wall | | CPU | | Allocated | | Heap after GC | | Caller share | |
|---|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|---|
| BinaryScan | hardwoodColumnViews | 39.6 ms | -0.1 % | 360 ms | +0.2 % | 388.8 MiB | +0.0 % | 179.9 MiB | +0.5 % | **0.93** |  |
| BinaryScan | hardwoodRowStrings | 221 ms | +0.3 % | 574 ms | +0.3 % | 786.2 MiB | -0.0 % | 294.5 MiB | +3.8 % | **0.98** |  |
| BloomFilter | hardwoodBloom[absent] | 0.0983 ms | +0.3 % | 0.167 ms | +0.8 % | 39.7 KiB | -0.3 % | 71.9 MiB | +0.1 % | 0.61 |  |
| DictionaryFilter | hardwoodRowIn | 2.19 ms | -0.5 % | 14.6 ms | -0.2 % | 13.7 MiB | -0.7 % | 92.8 MiB | +2.3 % | 0.52 |  |
| DictionaryFilter | hardwoodRowLtWide | 10.8 ms | +1.3 % | 37.8 ms | +0.4 % | 38.0 MiB | -0.0 % | 115.4 MiB | +1.0 % | 0.31 |  |
| Filter | hardwoodDefault[matchAll] | 4.86 ms | -0.1 % | 30.7 ms | +0.3 % | 41.9 MiB | +0.0 % | 96.4 MiB | +0.9 % | **0.81** |  |
| Filter | hardwoodDefault[selective] | 1.03 ms | +0.2 % | 5.06 ms | +0.1 % | 6.0 MiB | +0.3 % | 77.7 MiB | -0.8 % | 0.32 |  |
| Filter | hardwoodRowReader[matchAll] | 8.2 ms | +0.0 % | 30.7 ms | -0.2 % | 30.8 MiB | +0.0 % | 116.0 MiB | -2.5 % | **0.90** |  |
| Filter | hardwoodRowReader[selective] | 1.27 ms | +0.6 % | 5.39 ms | +1.9 % | 6.0 MiB | +0.4 % | 76.7 MiB | +0.8 % | 0.51 |  |
| FixedSizeListScan | columnFast[768] | 2.89 ms | +0.6 % | 14.7 ms | -1.1 % | 31.8 MiB | +0.0 % | 89.7 MiB | +0.7 % | **0.91** |  |
| FixedSizeListScan | rowFast[768] | 4.58 ms | -1.0 % | 15.1 ms | -0.6 % | 31.9 MiB | -0.0 % | 84.4 MiB | -3.3 % | **0.96** |  |
| FlatScan | columnarDrain | 30.2 ms | +0.0 % | 325 ms | +0.2 % | 557.9 MiB | +0.0 % | 528.0 MiB | +0.4 % | 0.32 |  |
| FlatScan | hardwoodColumnar | 54.4 ms | -0.0 % | 344 ms | +0.8 % | 625.3 MiB | +0.0 % | 462.0 MiB | -3.6 % | **0.88** |  |
| FlatScan | hardwoodRowReaderIndexed | 85 ms | -0.6 % | 365 ms | +0.2 % | 312.8 MiB | -0.0 % | 593.8 MiB | -9.1 % | **0.92** |  |
| FloatEncoding | hardwoodRead[ZSTD][ALP] | 7.06 ms | +0.5 % | 42.2 ms | +1.2 % | 96.7 MiB | +0.0 % | 246.6 MiB | +1.6 % | 0.75 |  |
| FloatEncoding | hardwoodRead[ZSTD][BYTE_STREAM_SPLIT] | 8.5 ms | -0.1 % | 72.2 ms | +0.0 % | 93.6 MiB | +0.0 % | 248.2 MiB | -0.2 % | 0.51 |  |
| FloatEncoding | hardwoodWrite[ZSTD][ALP] | 17 ms | +0.4 % | 155 ms | +0.6 % | 80.0 MiB | +0.1 % | 311.0 MiB | +7.0 % | **0.89** |  |
| FloatEncoding | hardwoodWrite[ZSTD][BYTE_STREAM_SPLIT] | 28 ms | -0.8 % | 269 ms | -1.0 % | 198.0 MiB | -0.1 % | 360.9 MiB | +1.8 % | 0.76 |  |
| MixedRead | hardwoodColumnIdCity | 3 ms | +0.3 % | 22.6 ms | +0.7 % | 32.4 MiB | +0.0 % | 99.7 MiB | +2.2 % | **0.88** |  |
| MixedRead | hardwoodColumnIdCityFiltered | 5.2 ms | +0.7 % | 29.2 ms | +1.2 % | 40.0 MiB | -0.0 % | 106.9 MiB | -14.7 % | **0.91** |  |
| MixedRead | hardwoodColumnIdTags | 6.14 ms | -0.2 % | 62 ms | +0.0 % | 97.8 MiB | -0.0 % | 129.6 MiB | +2.8 % | **0.84** |  |
| MixedRead | hardwoodColumnIdTagsFiltered | 16.1 ms | +7.1 % | 57.7 ms | +1.7 % | 111.6 MiB | -0.2 % | 140.5 MiB | +5.5 % | **0.95** |  |
| MixedRead | hardwoodRowIdCity | 8.59 ms | -0.0 % | 26.6 ms | +0.1 % | 30.3 MiB | +0.0 % | 118.0 MiB | +11.0 % | **0.95** |  |
| MixedRead | hardwoodRowIdCityFiltered | 9.24 ms | +0.9 % | 29.3 ms | +0.0 % | 30.5 MiB | -0.0 % | 105.1 MiB | -0.1 % | **0.95** |  |
| MixedRead | hardwoodRowIdTags | 37.8 ms | +0.1 % | 80.8 ms | -1.8 % | 82.1 MiB | -0.1 % | 111.1 MiB | -0.4 % | **0.98** |  |
| MixedRead | hardwoodRowIdTagsFiltered | 29.2 ms | +1.0 % | 70.6 ms | -0.4 % | 82.6 MiB | +0.1 % | 122.9 MiB | -8.1 % | **0.97** |  |
| NarrowScan | hardwoodColumnar | 28.2 ms | +0.0 % | 204 ms | +0.4 % | 269.9 MiB | -0.0 % | 446.9 MiB | +7.7 % | 0.40 |  |
| NarrowScan | hardwoodRowReaderIndexed | 42.5 ms | +0.2 % | 222 ms | +0.0 % | 83.0 MiB | +0.1 % | 230.0 MiB | +0.0 % | **0.85** |  |
| NestedColumnScan | hardwoodColumnReaders | 503 ms | +0.3 % | 5,730 ms | -0.2 % | 6.3 GiB | +0.1 % | 369.9 MiB | +3.9 % | 0.57 |  |
| NestedScan | hardwoodRowReaderGeneric | 97.9 ms | -0.7 % | 250 ms | +0.0 % | 315.3 MiB | +0.0 % | 415.0 MiB | +0.2 % | **0.97** |  |
| NestedScan | hardwoodRowReaderTyped | 92 ms | +2.0 % | 235 ms | +1.2 % | 262.3 MiB | +0.1 % | 397.1 MiB | -3.9 % | **0.97** |  |
| NullableScan | hardwoodColumns[10] | 12.6 ms | -0.0 % | 104 ms | +0.2 % | 130.5 MiB | +0.0 % | 105.0 MiB | -4.8 % | **0.91** |  |
| NullableScan | hardwoodColumns[50] | 12.2 ms | +0.7 % | 80.1 ms | -0.4 % | 126.3 MiB | +0.0 % | 153.7 MiB | +6.0 % | **0.91** |  |
| OneBrc | hardwoodColumnIds | 273 ms | -0.2 % | 650 ms | -0.2 % | 1.1 GiB | -0.0 % | 154.0 MiB | +1.8 % | **0.99** |  |
| OneBrc | hardwoodColumnSplits | 83.9 ms | +0.2 % | 1,187 ms | +0.1 % | 1.2 GiB | -0.0 % | 1.3 GiB | +108.4 % | 0.03 |  |
| S3Scan | hardwoodFixedSizeBloomLookup | 265 ms | +0.0 % | 30 ms | +4.3 % | 21.6 MiB | +0.1 % |  |  | 0.01 |  |
| S3Scan | hardwoodLargeBloomLookup | 82.1 ms | +0.1 % | 23.1 ms | +3.4 % | 7.1 MiB | -0.1 % |  |  | 0.02 |  |
| S3Scan | hardwoodMultiFileScan | 164 ms | +0.3 % | 266 ms | +9.1 % | 475.6 MiB | +0.1 % | 205.0 MiB | -5.0 % | 0.18 |  |
| S3Scan | hardwoodProjectedScan | 112 ms | +0.3 % | 67.8 ms | +1.7 % | 106.0 MiB | +0.0 % | 132.6 MiB | -1.5 % | 0.06 |  |
| S3Scan | hardwoodRemoteBesideWideRemote | 115 ms | -0.1 % | 202 ms | +2.0 % | 340.0 MiB | -0.0 % | 388.5 MiB | -0.5 % | 0.06 |  |
| S3Scan | hardwoodWideFilteredScan | 205 ms | -0.2 % | 64 ms | -16.9 % | 39.7 MiB | -0.0 % | 83.0 MiB | +0.3 % | 0.03 |  |
| ScatteredFilter | hardwoodColumns | 19.5 ms | -0.0 % | 271 ms | +0.2 % | 58.5 MiB | -0.1 % | 180.1 MiB | -2.3 % | 0.20 |  |
| TimeWindow | hardwoodColumnFiltered[last25pct] | 3.24 ms | +0.3 % | 21.5 ms | +0.1 % | 27.7 MiB | -0.0 % | 99.5 MiB | +0.7 % | 0.70 |  |
| TimeWindow | hardwoodRowFiltered[last25pct] | 5.75 ms | +0.4 % | 23.7 ms | +3.0 % | 24.1 MiB | -0.1 % | 99.7 MiB | +2.7 % | **0.84** |  |
| WideScan | hardwoodColumnar | 106 ms | +1.7 % | 219 ms | +1.4 % | 225.6 MiB | +1.1 % | 406.1 MiB | +16.5 % | 0.76 |  |
| Write | hardwoodColumnarTaxi[ZSTD] | 65.5 ms | +0.2 % | 376 ms | +0.0 % | 136.5 MiB | +0.1 % | 424.8 MiB | +1.3 % | 0.63 |  |
| Write | hardwoodColumnar[ZSTD] | 20.4 ms | +0.4 % | 90 ms | -0.2 % | 82.3 MiB | -0.0 % | 142.6 MiB | +2.4 % | 0.78 |  |
| Write | hardwoodRow[ZSTD] | 49.8 ms | +0.1 % | 108 ms | -0.4 % | 120.7 MiB | +0.0 % | 174.8 MiB | +2.2 % | **0.85** |  |

## Change points

Found tonight: a regression at a commit a night measured, a contender unstable when it has not settled for 3 nights in a row, history at a commit only a backfill measured, and improvements.

None.
