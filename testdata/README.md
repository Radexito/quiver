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

`encodings.parquet` exercises the non-dictionary Parquet encodings:

```python
import pyarrow as pa, pyarrow.parquet as pq
t = pa.table({
    's1': pa.array(['apple', 'appliance', 'apply', None, 'banana', ''], pa.string()),
    's2': pa.array(['x', 'xy', 'xyz', None, 'xyzzy', 'z'], pa.string()),
    'n': pa.array([10, None, -3, 7, 0, 1], pa.int64()),
    'f': pa.array([0.5, None, -1.25, 3.0, 0.0, 2.5], pa.float64()),
    'g': pa.array([1.5, 2.5, None, -0.5, 8.0, 4.0], pa.float32()),
})
pq.write_table(t, 'testdata/encodings.parquet', use_dictionary=False,
               column_encoding={'s1': 'DELTA_BYTE_ARRAY',
                                's2': 'DELTA_LENGTH_BYTE_ARRAY',
                                'n': 'DELTA_BINARY_PACKED'},
               use_byte_stream_split=['f', 'g'],
               data_page_version='1.0')
```

`bloom_pyarrow.parquet` holds an Int64 column `0..999` with a pyarrow-written
bloom filter, used to cross-check Quiver's split-block bloom filter:

```python
import pyarrow as pa, pyarrow.parquet as pq
t = pa.table({'x': pa.array(range(1000), pa.int64())})
pq.write_table(t, 'testdata/bloom_pyarrow.parquet',
               bloom_filter_options={'x': {'ndv': 1000, 'fpp': 0.01}})
```

`multipage.parquet` is a 10,000-row Int64 column written with small data pages
and a page index, used by the page-skipping tests:

```python
import pyarrow as pa, pyarrow.parquet as pq
t = pa.table({'x': pa.array(range(10_000), pa.int64())})
pq.write_table(t, 'testdata/multipage.parquet', use_dictionary=False,
               compression='NONE', data_page_version='1.0',
               data_page_size=1024, write_page_index=True)
```

`nested_multipage.parquet` is a 2,000-row file with a flat `id`, a nullable
`xs: list<int64>`, a `label: string`, a nullable `pt: struct<x: int64, y: string>`
and an `events: list<struct<kind: string, value: int64>>`, written with small
data pages and page indexes so page skipping can be checked on nested columns:

```python
import pyarrow as pa, pyarrow.parquet as pq
n = 2000
xs = [None if i % 10 == 0 else ([] if i % 10 == 1 else [i, i + 1]) for i in range(n)]
pts = [None if i % 10 == 0 else {'x': i, 'y': f'v{i % 13}'} for i in range(n)]
events = [[] if i % 7 == 0 else [{'kind': 'k', 'value': i},
                                   {'kind': 'm', 'value': i + 5}] for i in range(n)]
t = pa.table({
    'id': pa.array(range(n), pa.int64()),
    'xs': pa.array(xs, pa.list_(pa.int64())),
    'label': pa.array([f'row-{i % 7}' for i in range(n)], pa.string()),
    'pt': pa.array(pts, pa.struct([('x', pa.int64()), ('y', pa.string())])),
    'events': pa.array(events, pa.list_(pa.struct([('kind', pa.string()),
                                                    ('value', pa.int64())]))),
})
pq.write_table(t, 'testdata/nested_multipage.parquet',
               use_dictionary=False, compression='NONE',
               data_page_version='1.0', data_page_size=1024,
               write_page_index=True)
```

`struct_groups.parquet` has three row groups with a nullable struct column:
rows 0..99 hold `{x: i, y: "low"}`, rows 100..199 hold `{x: 1000 + i, y: "high"}`
and rows 200..299 are null structs. It checks multi-leaf row-group pruning:

```python
import pyarrow as pa, pyarrow.parquet as pq
rows = [{'x': i, 'y': 'low'} for i in range(100)]
rows += [{'x': 1000 + i, 'y': 'high'} for i in range(100, 200)]
rows += [None] * 100
t = pa.table({
    'id': pa.array(range(300), pa.int64()),
    'pt': pa.array(rows, pa.struct([('x', pa.int64()), ('y', pa.string())])),
})
pq.write_table(t, 'testdata/struct_groups.parquet', row_group_size=100,
               use_dictionary=False, compression='NONE',
               data_page_version='1.0', write_page_index=True)
```

`lz4.parquet` and `brotli.parquet` are 200-row files written by pyarrow with
the LZ4 and Brotli codecs, used by the codec reader tests:

```python
import pyarrow as pa, pyarrow.parquet as pq
t = pa.table({'x': pa.array(list(range(200)), pa.int64()),
               's': pa.array(['abcde' * 3 for _ in range(200)], pa.string())})
pq.write_table(t, 'testdata/lz4.parquet', compression='LZ4')
pq.write_table(t, 'testdata/brotli.parquet', compression='BROTLI')
```

`nested_dict.parquet` has a `tags: list<string>`, a
`pt: struct<x: int64, k: string>` and a `mat: list<list<string>>`, written by
pyarrow with dictionary encoding on the string leaves. It exercises nested
dictionary reconstruction and deep list-of-list offsets:

```python
import pyarrow as pa, pyarrow.parquet as pq
t = pa.table({
    'tags': pa.array([['a', 'b'], [], None, ['b', 'a']], pa.list_(pa.string())),
    'pt': pa.array([{'x': 1, 'k': 'lo'}, None, {'x': 2, 'k': 'hi'}, {'x': 3, 'k': 'lo'}],
                   pa.struct([('x', pa.int64()), ('k', pa.string())])),
    'mat': pa.array([[['p', 'q']], [['q']], None, [['p', 'p']]],
                    pa.list_(pa.list_(pa.string()))),
})
pq.write_table(t, 'testdata/nested_dict.parquet', use_dictionary=True,
               compression='NONE')
```

`map.parquet` has an `id: int64`, a `m: map<string, int64>` (with null, empty,
null-value and repeated-key entries) and a `nested: struct<m: map<string, int64>>`,
written by pyarrow. Quiver represents Parquet MAP columns in Arrow as
`List<Struct<key, value>>` and restores the `MAP` annotation on write:

```python
import pyarrow as pa, pyarrow.parquet as pq
mt = pa.map_(pa.string(), pa.int64())
t = pa.table({
    'id': pa.array([0, 1, 2, 3, 4, 5], pa.int64()),
    'm': pa.array([
        [('a', 1), ('b', None)], [], None, [('c', 3)],
        [('a', 10), ('d', 40)], [('e', None)],
    ], type=mt),
    'nested': pa.array([
        {'m': [('x', 1)]}, None, {'m': []}, {'m': [('y', 2), ('z', 3)]},
        {'m': None}, {'m': [('x', 9)]},
    ], pa.struct([('m', mt)])),
})
pq.write_table(t, 'testdata/map.parquet', compression='NONE')
```
