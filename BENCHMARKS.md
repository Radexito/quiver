# Benchmarks

Machine: AMD Ryzen 9 9950X, Linux x86-64, Blood 0.0.20.
Run with `.tools/blood/blood bench --samples 20`.

## Current numbers

| Benchmark | median | min | allocs | heap |
|---|---|---|---|---|
| `bench_decode_flat` (20k rows, i64/f64/str/bool) | 0.10 ms | 0.09 ms | 52 | 0.79 MB |
| `bench_decode_flat_nulls` (50% nulls, mixed) | 0.11 ms | 0.11 ms | 48 | 0.68 MB |
| `bench_decode_binary_heavy` (long strings, 20% nulls) | 0.06 ms | 0.06 ms | 23 | 2.16 MB |
| `bench_decode_nested` (20k rows, `List<Int64>` x3) | 0.13 ms | 0.13 ms | 34 | 0.93 MB |
| `bench_decode_nested_pages` (128-row pages) | 0.15 ms | 0.15 ms | 32 | 0.93 MB |
| `bench_decode_nested_deep` (`List<List<Int64>>`) | 0.26 ms | 0.26 ms | 49 | 1.38 MB |
| `bench_decode_list_struct` (`List<Struct<i64,str>>`) | 0.27 ms | 0.27 ms | 82 | 2.58 MB |
| `bench_decode_list_nulls` (null/empty lists, null elements) | 0.25 ms | 0.25 ms | 58 | 1.52 MB |
| `bench_encode_flat` (dictionary auto) | 0.30 ms | 0.30 ms | 226 | 3.16 MB |
| `bench_encode_flat_plain` (dictionary off) | 0.24 ms | 0.24 ms | 181 | 3.08 MB |
| `bench_encode_flat_nulls` | 0.27 ms | 0.27 ms | 186 | 1.59 MB |
| `bench_encode_binary_heavy` | 0.19 ms | 0.18 ms | 114 | 9.30 MB |
| `bench_encode_nested` (`List<Int64>` x3) | 0.32 ms | 0.32 ms | 110 | 3.47 MB |
| `bench_encode_struct` (struct i64/f64/str) | 0.41 ms | 0.40 ms | 272 | 4.53 MB |
| `bench_encode_list_nulls` | 0.16 ms | 0.16 ms | 113 | 1.49 MB |
| `bench_decode_nested_multipage_full` (20k rows, 128-row pages) | 0.15 ms | 0.15 ms | 32 | 0.93 MB |
| `bench_decode_nested_multipage_filtered` (same, `Eq 1500`) | 0.05 ms | 0.05 ms | 744 | 2.01 MB |

## Optimization history

- Decode started at 3.20 ms / 3.37 ms (flat / nested).
- Moving leaf buffers instead of copying them: 0.92 / 0.99 ms.
- Range-or-list entry selections instead of `Vec<Vec<u64>>`: 0.70 / 0.86 ms.
- Removing the V1 tail copy (`Bytes.consume`) and preallocating level/value
  buffers: 0.33 / 0.42 ms.
- Direct top-level leaf path plus validity sink (no stored definition levels):
  flat 41 allocs, 1.18 MB heap.
- Round 1 in this session: dictionary decode fast path for all-valid pages with
  specialized widths, RLE hybrid decoder rewrite (reserve, width-1 path, exact
  position), decompressed payload handed to Arrow without a copy; encode got
  constant-level RLE runs, width-1 bit packing, prefilled definition vectors,
  buffer reservation, small-dictionary linear scan and hoisted stats views.
  Starting from 0.40 ms flat decode / 0.99 ms flat encode, this reached
  0.40 → 0.12 ms decode and 0.99 → 0.35 ms encode before round 2.
- Round 2: fixed the multi-page repetition-level bug found by the new nested
  multi-page benchmark, specialized nullable flat emission, cached the last
  dictionary string, unrolled the width-1 level packer, skipped validity bits
  on all-valid pages and skipped V2 definition-level decoding when
  `num_nulls == 0`.
  Benchmarks at the start of round 2 vs after:
  - `bench_decode_flat`: 0.40 → 0.10 ms
  - `bench_decode_nested`: 0.49 → 0.13 ms
  - `bench_decode_list_struct`: 0.92 → 0.27 ms
  - `bench_decode_nested_deep`: 0.80 → 0.26 ms
  - `bench_encode_flat`: 0.99 → 0.30 ms
  - `bench_encode_nested`: 0.76 → 0.32 ms
  - `bench_encode_struct`: 1.14 → 0.41 ms
  - `bench_encode_binary_heavy`: 0.42 → 0.19 ms

For context, pyarrow 27 (the C++ reference implementation) on the same machine
reads the equivalent uncompressed PLAIN files in about 0.21 ms (flat) and
0.36 ms (nested), and writes them in about 1.56 ms and 1.82 ms. Quiver is now
at or faster than pyarrow on these shapes.
