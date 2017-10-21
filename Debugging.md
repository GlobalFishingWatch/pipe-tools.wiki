### AttributeError: 'FieldList' object has no attribute '_FieldList__field'

You get this error message when you have something in a PTransform class that is not pickleable.   

For instance, bigquery.TableReference, along with all the messages types in the bigquery V2 api, are not pickleable, so if you put one into a PTransform or custom Sink, it will fail when it tries to pickle and unpickle the class at runtime.

Example
```python
class BigQueryDatePartitionedSink(DatePartitionedFileSink):
    DATE_FORMAT='%Y%m%d'

    def __init__(self, temp_gcs_location, table, dataset=None, project=None, schema=None,
                 create_disposition=BigQueryDisposition.CREATE_IF_NEEDED,
                 write_disposition=BigQueryDisposition.WRITE_APPEND,
                 test_client=None, temp_shards_per_day=0):

        self.temp_shards_per_day = temp_shards_per_day or DEFAULT_TEMP_SHARDS_PER_DAY

        # ERROR!  TableReference returned by decode_table_ref() does not pickle!
        self.table_reference = decode_table_ref(table, dataset, project)
        self.project_id = project or self.table_reference.projectId

        # store schema as a dict so that it will pickle
        self.table_schema_dict = WriteToBigQuery.table_schema_to_dict(parse_table_schema(schema))
        self.create_disposition = create_disposition
        self.write_disposition = write_disposition
        self.client=BigQueryWrapper()

```

the stack dump might look like this

```
...
    self.args = pickler.loads(pickler.dumps(self.args))
  File "/Users/paul/github/pipe-tools/venv/lib/python2.7/site-packages/apache_beam/internal/pickler.py", line 225, in loads
    return dill.loads(s)
  File "/Users/paul/github/pipe-tools/venv/lib/python2.7/site-packages/dill/dill.py", line 277, in loads
    return load(file)
  File "/Users/paul/github/pipe-tools/venv/lib/python2.7/site-packages/dill/dill.py", line 266, in load
    obj = pik.load()
  File "/usr/local/Cellar/python/2.7.12/Frameworks/Python.framework/Versions/2.7/lib/python2.7/pickle.py", line 864, in load
    dispatch[key](self)
  File "/usr/local/Cellar/python/2.7.12/Frameworks/Python.framework/Versions/2.7/lib/python2.7/pickle.py", line 1188, in load_append
    list.append(value)
  File "/Users/paul/github/pipe-tools/venv/lib/python2.7/site-packages/apitools/base/protorpclite/messages.py", line 1142, in append
    self.__field.validate_element(value)
AttributeError: 'FieldList' object has no attribute '_FieldList__field'
```
