# Benchmarks

Machine: AMD Ryzen 9 9950X, Linux x86-64, Blood 0.0.20.
Run with `.tools/blood/blood bench --samples 10`.

| Benchmark | median | min |
|---|---|---|
| `bench_encode_flat` (20k rows, i64/f64/str/bool) | 7.07 ms | 2.69 ms |
| `bench_decode_flat` (same data) | 0.70 ms | 0.62 ms |
| `bench_encode_nested` (20k rows, `List<Int64>` x3) | 6.32 ms | 2.24 ms |
| `bench_decode_nested` (same data) | 0.86 ms | 0.82 ms |

Decode was 3.20 ms / 3.37 ms (flat / nested) originally, 0.92 ms / 0.99 ms
after moving leaf buffers instead of copying them, and 0.70 ms / 0.86 ms after
replacing the per-leaf index lists with a range-or-list selection. Encode is
untouched and its numbers are noisy on this shared machine.

For context, pyarrow 27 (the C++ reference implementation) on the same machine
reads the equivalent uncompressed PLAIN files in about 0.21 ms (flat) and
0.36 ms (nested), and writes them in about 1.56 ms and 1.82 ms.

So writing is already competitive, while reading is 3-10x behind pyarrow. The
gap is in the assembly path: per-entry loops, index lists copied into
`Vec<Vec<u64>>`, and buffers copied with `Buffer.from_slice` instead of moved.
Those are the next optimization targets.
