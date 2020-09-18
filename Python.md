# Python

## Argparse

[How can I pass a list as a command-line argument with argparse?](https://stackoverflow.com/a/15753721)

```python
parser.add_argument('-s', '--sources', nargs='*', default=None, required=False,
    help="List of sources. Only used in update <mode>. Supply values separated by a space and without quotes.")
```

## String Formatting

### Literal String Interpolation

https://www.python.org/dev/peps/pep-0498/

https://stackoverflow.com/questions/6930982/how-to-use-a-variable-inside-a-regular-expression/55810892#55810892

### Old

See https://pyformat.info/

Thousand separator in format string with floats:
```
>>>'{0:,.2f}'.format(123466666)
'123,466,666.00'
```

## Check Version of Python Module

```bash
$ pip freeze | grep lxml
lxml==2.3
```

or

```python
>>> import statlib
>>> print(statlib.__version__) 
```

## Some useful, non-standard packages to remember

```
pip install pandas_profiling
pip install git+https://github.com/WillKoehrsen/feature-selector
```