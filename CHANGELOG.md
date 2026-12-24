# Changelog

## 0.1.0

- `quiver.Table` and `quiver.parquet.encode` / `encode_table`: Arrow to Parquet
  for flat and nested (`List`, `Struct`) schemas, with Dremel repetition and
  definition levels, V1 and V2 data pages, multi-page chunks, PLAIN, dictionary,
  DELTA_BINARY_PACKED, DELTA_LENGTH_BYTE_ARRAY, DELTA_BYTE_ARRAY and
  BYTE_STREAM_SPLIT encodings, and Snappy, Gzip, Zstd and LZ4_RAW compression.
- Temporal logical types (DATE, TIME, TIMESTAMP, INT96), FIXED_LEN_BYTE_ARRAY
  and unsigned integer annotations.
- Per-column statistics, `ColumnIndex`, `OffsetIndex`, split-block bloom
  filters, and row-group/page predicate pruning.
- `quiver.parquet.decode_file`, `decode_file_filtered` and
  `decode_file_filtered_rows`: rebuild Arrow record batches from Parquet with
  exact row filtering, page skipping and codec support for Snappy, Gzip, Zstd,
  LZ4, LZ4_RAW and Brotli.
- `quiver.parquet.CompactWriter` / `CompactReader` for Thrift compact protocol.
- Demo CLI: `write`, `convert`, `ipc2parquet`, `inspect`, `filter`.
- 81 tests and pyarrow 27 interoperability fixtures; see `BENCHMARKS.md` for
  performance measurements and optimization history.
