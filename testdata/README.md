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
