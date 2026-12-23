# Quiver

Arrow and Parquet support for [Blood](https://blood-lang.org), the systems
language with typed effects, ownership and a self-hosting compiler.

Quiver fills the Arrow/Parquet gaps in Blood's bundled packages: a table type,
a Parquet writer, and a Parquet reader that rebuilds Arrow record batches.
Blood's `parquet` package reads metadata and aggregate queries; Quiver reads and
writes whole columns.

## Features

- `quiver.Table`: an Arrow schema plus record batches, with row/column counts.
- `quiver.parquet.encode` / `encode_table`: Arrow to Parquet.
  - One row group per record batch.
  - PLAIN values, V1 data pages, optional Snappy compression.
  - Boolean, signed/unsigned integers, float32/float64, UTF-8 and binary
    strings, date32/date64, time, timestamp and duration.
  - Nested `List` and `Struct` columns, with full repetition/definition
    levels (Dremel shredding).
- `quiver.parquet.decode_file` / `decode_schema`: Parquet to Arrow.
  - Reads the footer metadata through Blood's `parquet` package.
  - Handles V1 and V2 data pages, PLAIN and dictionary encodings, and
    RLE-encoded booleans.
  - Decodes Snappy, Gzip and Zstd compressed pages.
- `quiver.parquet.CompactWriter` / `CompactReader`: Thrift compact protocol.

Round trips are covered by tests through Blood's own `parquet` reader, and the
output is verified against Apache Arrow's reference implementation (pyarrow):
files written by Quiver are read by pyarrow, and pyarrow files (including its
default dictionary-encoded, Snappy-compressed V2 pages) converted by Quiver
read back as equal tables. Fixtures live in `testdata/`.

## CLI

The package has a small demo entry:

```sh
blood run -- write /tmp/quiver_demo.parquet
blood run -- convert /tmp/pyarrow_in.parquet /tmp/quiver_out.parquet
```

`convert` decodes a Parquet file into Arrow batches and writes it back.

## Layout

| Path | Contents |
|---|---|
| `lib.blood` | Package constants |
| `main.blood` | Demo CLI (`write`, `convert`) |
| `table.blood` | `quiver.Table` |
| `error.blood` | `quiver.Error` |
| `parquet/compact.blood` | Thrift compact-protocol writer |
| `parquet/thrift_reader.blood` | Thrift compact-protocol reader |
| `parquet/writer.blood` | Arrow to Parquet encoder |
| `parquet/reader.blood` | Parquet to Arrow decoder |
| `parquet/*_tests.blood` | Tests |

## Development

The Blood toolchain is vendored under `.tools/blood` (not checked in):

```sh
.tools/blood/blood check
.tools/blood/blood test
```

Dependencies (`arrow`, `parquet`) come from Blood's own package repository and
are pinned in `package.lock`.

## Known limits

- The reader still assumes a flat schema; nested columns are written but not
  yet read back. (Blood's own `parquet` metadata parser rejects nested
  schemas, so the nested reader needs Quiver's own footer parser.)
- Dictionary-typed Arrow columns are not written.
- The writer emits PLAIN V1 pages only (optionally Snappy-compressed).
- Parquet level encodings other than RLE/bit-packed are not decoded.
