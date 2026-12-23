# Benchmarks

Machine: AMD Ryzen 9 9950X, Linux x86-64, Blood 0.0.20.
Run with `.tools/blood/blood bench --samples 10`.

| Benchmark | median | min |
|---|---|---|
| `bench_encode_flat` (20k rows, i64/f64/str/bool) | 0.83 ms | 0.60 ms |
| `bench_decode_flat` (same data) | 0.21 ms | 0.19 ms |
| `bench_encode_nested` (20k rows, `List<Int64>` x3) | 0.80 ms | 0.67 ms |
| `bench_encode_struct` (20k rows, struct i64/f64/str) | 0.81 ms | 0.73 ms |
| `bench_decode_flat_nulls` (50% nulls, mixed) | 0.24 ms | 0.20 ms |
| `bench_decode_list_nulls` (null/empty lists, null elements) | 0.46 ms | 0.43 ms |
| `bench_encode_flat_nulls` | 0.78 ms | 0.74 ms |
| `bench_encode_list_nulls` | 0.35 ms | 0.32 ms |
| `bench_decode_binary_heavy` (long strings, 20% nulls) | 0.11 ms | 0.10 ms |
| `bench_encode_binary_heavy` | 0.37 ms | 0.34 ms |
| `bench_decode_nested` (same data) | 0.40 ms | 0.37 ms |

Decode was 3.20 ms / 3.37 ms (flat / nested) originally, 0.92 / 0.99 after
moving leaf buffers, 0.70 / 0.86 after range-or-list selections, and
0.33 / 0.42 after removing the V1 tail copy and preallocating level and value
buffers (allocs 181 -> 65, heap 4.67 -> 1.43 MB for flat).

Decode medians move with machine load; the numbers above are one run and the
allocation counts are the steadier evidence. The nested path dropped from 74
to 33 allocations and from 2.63 to 1.11 MB heap after removing the per-list
slot-start vector (offsets now come from a single pass), and to 0.93 MB after
repetition levels were stored as bytes. The suite now also covers nested lists
and lists of structs. The bench suite
also covers null-heavy flat data, lists with null/empty entries and null
elements, struct columns, and long binary/string columns. Byte-array decode
tracks memory bandwidth: tightening its bounds checks left the time flat, but
removing the per-page payload copy (V1 pages are now read in place) cut flat
decode heap from 1.18 to 0.70 MB and binary decode from 4.15 to 2.16 MB, bringing
flat decode to pyarrow's ~0.2 ms. A direct
top-level leaf path (no index selection or plan walk, null bitmap only when
needed, no stored definition levels) brought flat decode to 41 allocations and
1.18 MB heap per iteration, from 65 and 1.43 MB.

Encode improved a lot: a bulk-append fast path for flat primitive leaves (no
per-row dispatch, whole value spans copied at once) took `bench_encode_flat`
from 6.50 ms median / 2.06 ms min to 0.80 ms / 0.63 ms, with allocs 253 -> 165
and heap 5.20 -> 3.52 MB. A specialized list-of-primitive walk took
`bench_encode_nested` from 2.31 ms / 1.84 ms to 0.80 ms / 0.67 ms, and a
struct-of-primitive walk took `bench_encode_struct` from 2.21 ms / 2.08 ms to
about 0.81 ms / 0.73 ms.

For context, pyarrow 27 (the C++ reference implementation) on the same machine
reads the equivalent uncompressed PLAIN files in about 0.21 ms (flat) and
0.36 ms (nested), and writes them in about 1.56 ms and 1.82 ms.

So writing is already competitive, while reading is 3-10x behind pyarrow. The
gap is in the assembly path: per-entry loops, index lists copied into
`Vec<Vec<u64>>`, and buffers copied with `Buffer.from_slice` instead of moved.
Those are the next optimization targets.
