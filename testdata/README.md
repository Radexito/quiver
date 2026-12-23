# Test fixtures

`pyarrow_default.parquet` and `pyarrow_dict_v1.parquet` are written by Apache
Arrow's reference implementation (pyarrow) and read back by Quiver's tests.

Regenerate them from the repository root with:

```python
import pyarrow as pa, pyarrow.parquet as pq
schema = pa.schema([
    ('a', pa.int64(), False), ('b', pa.int32(), True), ('c', pa.float64(), True),
    ('d', pa.float32(), False), ('e', pa.bool_(), True), ('f', pa.string(), True),
    ('g', pa.binary(), False), ('h', pa.uint32(), True),
])
data = {
    'a': [1, 2, 3], 'b': [1, None, -3], 'c': [1.5, None, -2.25],
    'd': [0.5, -1.0, 2.0], 'e': [True, None, False], 'f': ['a', None, 'ccc'],
    'g': [b'xy', b'', b'zzz'], 'h': [7, None, 9],
}
t = pa.table(data, schema=schema)
# Defaults: dictionary encoding, Snappy, DataPageV2, RLE booleans.
pq.write_table(t, 'testdata/pyarrow_default.parquet')
# V1 data pages, still dictionary encoded.
pq.write_table(t, 'testdata/pyarrow_dict_v1.parquet', data_page_version='1.0')
```

The expected values live in `parquet/interop_tests.blood`.

`nested.arrow` is an Arrow IPC file with nested columns, used by the nested
writer tests:

```python
import pyarrow as pa, pyarrow.ipc as ipc
point = pa.struct([('x', pa.int64()), ('y', pa.float64())])
event = pa.struct([('kind', pa.string()), ('value', pa.int64())])
schema = pa.schema([
    ('id', pa.int64()),
    ('point', point),
    ('tags', pa.list_(pa.string())),
    ('events', pa.list_(event)),
    ('nested', pa.struct([('vals', pa.list_(pa.int32()))])),
])
t = pa.table({
    'id': [1, 2, 3],
    'point': [{'x': 1, 'y': 1.5}, None, {'x': 3, 'y': None}],
    'tags': [['a', 'b'], [], None],
    'events': [[{'kind': 'u', 'value': 10}], [],
               [{'kind': 'v', 'value': 30}, {'kind': 'w', 'value': 31}]],
    'nested': [{'vals': [1, 2]}, {'vals': []}, None],
}, schema=schema)
with pa.OSFile('testdata/nested.arrow', 'wb') as f:
    with ipc.new_file(f, t.schema) as w:
        w.write_table(t)
```

`nested.parquet` is the nested IPC fixture written as Parquet by Quiver:

```sh
.tools/blood/blood run -- ipc2parquet testdata/nested.arrow testdata/nested.parquet
```
