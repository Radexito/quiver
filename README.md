# Quiver

Arrow and Parquet support for [Blood](https://blood-lang.org), the systems
language with typed effects, ownership and a self-hosting compiler.

Quiver is the place where the Arrow/Parquet gaps in Blood's bundled packages get
filled: higher-level table helpers, a Parquet writer, and (soon) a Parquet to
Arrow reader.

## Status

- `quiver.Table`: an Arrow schema plus record batches, with row/column counts.
- `quiver.parquet.CompactWriter`: Thrift compact-protocol encoder for Parquet
  metadata.
- `quiver.parquet.encode`: writes flat Arrow record batches as Parquet files
  (PLAIN values, uncompressed V1 data pages, one row group per batch).
- Supported Arrow types: boolean, signed/unsigned integers, float32/float64,
  UTF-8 and binary strings, date32/date64, time, timestamp and duration.
- `quiver.parquet.encode_table`: the same for a `quiver.Table`.

Files written by Quiver round-trip through Blood's own `parquet` reader and are
read correctly by Apache Arrow's reference implementation (pyarrow).

## Layout

| Path | Contents |
|---|---|
| `lib.blood` | Package constants |
| `table.blood` | `quiver.Table` |
| `error.blood` | `quiver.Error` |
| `parquet/compact.blood` | Thrift compact-protocol writer |
| `parquet/writer.blood` | Arrow to Parquet encoder |
| `parquet/*_tests.blood` | Tests |

## Development

The Blood toolchain is vendored under `.tools/blood` (not checked in):

```sh
.tools/blood/blood check
.tools/blood/blood test
.tools/blood/blood run -- /tmp/quiver_demo.parquet
```

Dependencies (`arrow`, `parquet`) come from Blood's own package repository and
are pinned in `package.lock`.
