I originally wrote this to use the futures module (backported from Python 3), but the version below uses
`multiprocessing` instead so should run with vanilla Python. Could be cleaned up a bit more by using `argparse`
rather than mucking with `sys.argv` directly. Also some factoring of the main code block.


```
"""
Example Usage:

    $ python delete_tables.py machine_learning_dev_ttl_30d.test_dataflow_2016_01_01_current2*
    Found the following matching tables:
    test_dataflow_2016_01_01_current20120101
    test_dataflow_2016_01_01_current20120102
    test_dataflow_2016_01_01_current20120103
    test_dataflow_2016_01_01_current20120104
    test_dataflow_2016_01_01_current20120105
    ...2166 tables
    test_dataflow_2016_01_01_current20171211
    test_dataflow_2016_01_01_current20171212
    test_dataflow_2016_01_01_current20171213
    test_dataflow_2016_01_01_current20171214
    test_dataflow_2016_01_01_current20171215
    Delete tables (y/N)?y



"""
import fnmatch
import sys
import subprocess

# # Note need to `pip install futures` to get the concurrent.futures module
# from concurrent.futures import ThreadPoolExecutor
# def run_commands_in_parallel(commands, max_threads=32):
#     with ThreadPoolExecutor(min(max_threads, len(commands))) as exc:
#         for cmd in commands:
#             exc.submit(subprocess.check_call, cmd)

# Non futures version, so should work with vanilla Python
from multiprocessing.pool import ThreadPool
def run_commands_in_parallel(commands, max_threads=32):
    n_threads = min(max_threads, len(commands))
    pool = ThreadPool(n_threads)
    pool.map(subprocess.check_call, commands)
    pool.close()


MAX_TABLES_TO_LIST = 10
MAX_TABLES_TO_LS_FROM_BQ = 1000000

if __name__ == "__main__":
    # TODO: use argparse
    assert len(sys.argv) == 2
    pattern = sys.argv[1]
    dataset, table_pattern = pattern.split('.')
    command = ['bq', 'ls', '-n', str(MAX_TABLES_TO_LS_FROM_BQ), dataset]
    raw_output = subprocess.check_output(command)
    all_tables = [x.strip().split()[0] 
        for x in raw_output.strip().split('\n')[2:] if x.strip().endswith('TABLE')]
    tables = fnmatch.filter(all_tables, table_pattern)
    print("Found the following matching tables:")
    if len(tables) == 0:
        print('No matching tables')
        raise SystemExit(1)
    elif len(tables) <= MAX_TABLES_TO_LIST:    
        for x in tables:
            print(x)
    else:
        n = MAX_TABLES_TO_LIST // 2
        for x in tables[:n]:
            print(x)
        print('...{} tables'.format(len(tables) - MAX_TABLES_TO_LIST))
        for x in tables[-(MAX_TABLES_TO_LIST - n):]:
            print(x)
    if raw_input("Delete tables (y/N)?").upper() == 'Y':
        full_names = ['{}.{}'.format(dataset, x) for x in tables]
        commands = [['bq', 'rm', '-f', x] for x in full_names]
        run_commands_in_parallel(commands)
```