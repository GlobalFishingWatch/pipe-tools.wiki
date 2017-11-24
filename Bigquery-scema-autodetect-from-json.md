```
"""
Detect the bigquery schema that is implied by a collection of newline json that is suitable for 
loading into bigquery
"""
import json
import glob
import click


type_map = {
    'INT': 'INTEGER',
    'LONG': 'INTEGER',
    'STR': 'STRING',
    'UNICODE': 'STRING',
    'BOOL': 'BOOLEAN'
}


@click.command()
@click.argument('files', nargs=-1, type=click.Path())
def run(files):
    schema = {}
    for pattern in files:
        for file in glob.glob(pattern):
            with open(file) as f:
                for line in f:
                    msg = json.loads(line)
                    for k, v in msg.items():
                        if k not in schema:
                            schema[k] = type(v).__name__.upper()

    print ',\n'.join (['%s: %s' % (k, type_map.get(v,v)) for k, v in schema.items()])


if __name__ == '__main__':
    run()
```