# Changelog

## 0.1.2

- Read and write Parquet `MAP` columns (2-level and 3-level layouts) with the
  `MAP` converted/logical type annotation; Arrow representation is
  `List<Struct<key, value>>` until Blood's `arrow` package gains a native
  `MapArray`.
- Add `testdata/map.parquet` and `parquet/map_tests.blood` covering null/empty
  maps, null values, nested maps, filters and dictionary reconstruction.
- Clarify README: Parquet has no Union type.

## 0.1.1

- `decode_file_dictionary` (and the CLI `dict` command) now rebuild Arrow
  Dictionary arrays inside `List` and `Struct` columns, detect dictionary pages
  across all row groups, and handle `FixedSizeBinary` dictionary leaves.
- Writer now emits dictionary-encoded `Struct` children.
- Reader fixes nested list offset calculation when row selection indices are
  non-contiguous (`List<List<...>>`).
- Add `testdata/nested_dict.parquet` and nested dictionary/list regression tests.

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
