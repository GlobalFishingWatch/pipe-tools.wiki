### Add Window Timestamp to Elements

The only place you can get the parameters of the current window is inside the `process()` method of a `DoFn`
Like this

```python
import apache_beam as beam
from apache_beam import typehints
from apache_beam.typehints import Tuple

T = typehints.TypeVariable('T')

@typehints.with_input_types(T)
@typehints.with_output_types(Tuple[int],T])
class AddWindow(beam.DoFn):
    # return a tuple with the element and the start timestamp of the current window
    def process(self, element, window=beam.DoFn.WindowParam):
        yield (int(window.start), element)
```

You can also get the timestamp that was associated with the element using `TimestampedValue` with

```python
    def process(self, element, timestamp=beam.DoFn.TimestampParam):
```