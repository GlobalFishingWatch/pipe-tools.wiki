### AttributeError: 'FieldList' object has no attribute '_FieldList__field'

You get this error message when you have something in a PTransform class that is not pickleable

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
