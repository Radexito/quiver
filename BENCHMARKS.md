# Benchmarks

Machine: AMD Ryzen 9 9950X, Linux x86-64, Blood 0.0.20.
Run with `.tools/blood/blood bench --samples 10`.

| Benchmark | median | MB/s |
|---|---|---|
| `bench_encode_flat` (20k rows, i64/f64/str/bool) | 1.62 ms | 395 |
| `bench_decode_flat` (same data) | 2.18 ms | 222 |
| `bench_encode_nested` (20k rows, `List<Int64>` x3) | 1.27 ms | 378 |
| `bench_decode_nested` (same data) | 1.31 ms | 384 |

For context, pyarrow 27 (the C++ reference implementation) on the same machine
reads the equivalent uncompressed PLAIN files in about 0.21 ms (flat) and
0.36 ms (nested), and writes them in about 1.56 ms and 1.82 ms.

So writing is already competitive, while reading is 3-10x behind pyarrow. The
gap is in the assembly path: per-entry loops, index lists copied into
`Vec<Vec<u64>>`, and buffers copied with `Buffer.from_slice` instead of moved.
Those are the next optimization targets.
