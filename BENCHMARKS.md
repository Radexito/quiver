# Benchmarks

Machine: AMD Ryzen 9 9950X, Linux x86-64, Blood 0.0.20.
Run with `.tools/blood/blood bench --samples 10`.

| Benchmark | median | min |
|---|---|---|
| `bench_encode_flat` (20k rows, i64/f64/str/bool) | 6.50 ms | 2.06 ms |
| `bench_decode_flat` (same data) | 0.33 ms | 0.31 ms |
| `bench_encode_nested` (20k rows, `List<Int64>` x3) | 1.83 ms | 1.74 ms |
| `bench_decode_nested` (same data) | 0.42 ms | 0.37 ms |

Decode was 3.20 ms / 3.37 ms (flat / nested) originally, 0.92 / 0.99 after
moving leaf buffers, 0.70 / 0.86 after range-or-list selections, and
0.33 / 0.42 after removing the V1 tail copy and preallocating level and value
buffers (allocs 181 -> 65, heap 4.67 -> 1.43 MB for flat).

Encode medians are noisy on this shared machine; the best observed minimum
improved from 2.69 / 2.24 ms to 2.06 / 1.74 ms after column-major emission and
dropping a body copy for uncompressed pages.

For context, pyarrow 27 (the C++ reference implementation) on the same machine
reads the equivalent uncompressed PLAIN files in about 0.21 ms (flat) and
0.36 ms (nested), and writes them in about 1.56 ms and 1.82 ms.

So writing is already competitive, while reading is 3-10x behind pyarrow. The
gap is in the assembly path: per-entry loops, index lists copied into
`Vec<Vec<u64>>`, and buffers copied with `Buffer.from_slice` instead of moved.
Those are the next optimization targets.
