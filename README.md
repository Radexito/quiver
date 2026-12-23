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
- `quiver.parquet.decode_file` / `decode_schema`: Parquet to Arrow (flat).
  - Reads the footer metadata through Blood's `parquet` package.
  - Handles V1 and V2 data pages, PLAIN, dictionary, DELTA_BINARY_PACKED,
    DELTA_LENGTH_BYTE_ARRAY, DELTA_BYTE_ARRAY and BYTE_STREAM_SPLIT
    encodings, and RLE-encoded booleans.
  - Decodes Snappy, Gzip and Zstd compressed pages.
- `quiver.parquet.decode_nested_file`: Parquet to Arrow for any flat or
  nested List/Struct schema.
  - Quiver's own footer parser (`read_file_metadata`), since Blood's
    `parquet` package only accepts flat schemas.
  - Rebuilds nested arrays from repetition/definition levels.
  - A decode followed by an encode reproduces Quiver-written files byte for
    byte, and pyarrow's nested files read back as equal tables.
- `quiver.parquet.CompactWriter` / `CompactReader`: Thrift compact protocol.

Round trips are covered by tests through Blood's own `parquet` reader, and the
output is verified against Apache Arrow's reference implementation (pyarrow):
files written by Quiver are read by pyarrow, and pyarrow files (including its
default dictionary-encoded, Snappy-compressed V2 pages) converted by Quiver
read back as equal tables. Fixtures live in `testdata/`.

## CLI

The package has a small demo entry:

```sh
blood run -- write /tmp/quiver_demo.parquet [snappy]
blood run -- convert /tmp/pyarrow_in.parquet /tmp/quiver_out.parquet
blood run -- deep /tmp/pyarrow_nested.parquet /tmp/quiver_out.parquet
blood run -- ipc2parquet /tmp/in.arrow /tmp/out.parquet
blood run -- inspect /tmp/out.parquet
```

`convert` uses the flat reader, `deep` the general nested reader, and
`ipc2parquet` bridges Arrow IPC files into Parquet.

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

- Dictionary-typed Arrow columns are not written.
- The writer emits PLAIN V1 pages only (optionally Snappy-compressed).
- Parquet level encodings other than RLE/bit-packed are not decoded.
- `decode_file` (flat) and `decode_nested_file` (general) are separate paths;
  they will merge once the general path covers every flat fixture.
