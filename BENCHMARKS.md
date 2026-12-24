# Benchmarks

Machine: AMD Ryzen 9 9950X, Linux x86-64, Blood 0.0.20.
Run with `.tools/blood/blood bench --samples 20`.

## Current numbers

| Benchmark | median | min | allocs | heap |
|---|---|---|---|---|
| `bench_decode_flat` (20k rows, i64/f64/str/bool) | 0.12 ms | 0.12 ms | 49 | 0.79 MB |
| `bench_decode_flat_nulls` (50% nulls, mixed) | 0.12 ms | 0.12 ms | 45 | 0.68 MB |
| `bench_decode_binary_heavy` (long strings, 20% nulls) | 0.07 ms | 0.07 ms | 22 | 2.16 MB |
| `bench_decode_nested` (20k rows, `List<Int64>` x3) | 0.15 ms | 0.15 ms | 33 | 0.93 MB |
| `bench_decode_nested_pages` (128-row pages) | 0.16 ms | 0.16 ms | 31 | 0.93 MB |
| `bench_decode_nested_deep` (`List<List<Int64>>`) | 0.29 ms | 0.29 ms | 48 | 1.38 MB |
| `bench_decode_list_struct` (`List<Struct<i64,str>>`) | 0.27 ms | 0.27 ms | 81 | 2.58 MB |
| `bench_decode_list_nulls` (null/empty lists, null elements) | 0.22 ms | 0.22 ms | 57 | 1.52 MB |
| `bench_encode_flat` (dictionary auto) | 0.35 ms | 0.35 ms | 222 | 3.16 MB |
| `bench_encode_flat_plain` (dictionary off) | 0.29 ms | 0.29 ms | 177 | 3.08 MB |
| `bench_encode_flat_nulls` | 0.39 ms | 0.38 ms | 182 | 1.59 MB |
| `bench_encode_binary_heavy` | 0.22 ms | 0.22 ms | 114 | 9.30 MB |
| `bench_encode_nested` (`List<Int64>` x3) | 0.33 ms | 0.33 ms | 110 | 3.47 MB |
| `bench_encode_struct` (struct i64/f64/str) | 0.41 ms | 0.41 ms | 272 | 4.53 MB |
| `bench_encode_list_nulls` | 0.17 ms | 0.17 ms | 113 | 1.49 MB |
| `bench_decode_nested_multipage_full` (20k rows, 128-row pages) | 0.16 ms | 0.16 ms | 31 | 0.93 MB |
| `bench_decode_nested_multipage_filtered` (same, `Eq 1500`) | 0.05 ms | 0.05 ms | 743 | 2.01 MB |

## Optimization history

- Decode started at 3.20 ms / 3.37 ms (flat / nested).
- Moving leaf buffers instead of copying them: 0.92 / 0.99 ms.
- Range-or-list entry selections instead of `Vec<Vec<u64>>`: 0.70 / 0.86 ms.
- Removing the V1 tail copy (`Bytes.consume`) and preallocating level/value
  buffers: 0.33 / 0.42 ms.
- Direct top-level leaf path plus validity sink (no stored definition levels):
  flat 41 allocs, 1.18 MB heap.
- Dictionary decode fast path for all-valid pages with specialized widths, RLE
  hybrid decoder rewrite (reserve, width-1 path, no per-value length checks),
  and decompressed payload handed to Arrow without a copy: flat decode
  0.12 ms, 49 allocations, 0.79 MB heap.
- Encode: bulk-append for flat primitive leaves, specialized list-of-primitive
  and struct-of-primitive walks, constant-level RLE runs and width-1 bit
  packing, prefilled definition vectors, buffer reservation, small-dictionary
  linear scan, hoisted value views in stats. `bench_encode_flat` went from
  6.50 ms to 0.35 ms median; `bench_encode_nested` from 2.31 ms to 0.33 ms;
  `bench_encode_struct` from 2.21 ms to 0.41 ms.

For context, pyarrow 27 (the C++ reference implementation) on the same machine
reads the equivalent uncompressed PLAIN files in about 0.21 ms (flat) and
0.36 ms (nested), and writes them in about 1.56 ms and 1.82 ms. Quiver is now
at or faster than pyarrow on these shapes.
