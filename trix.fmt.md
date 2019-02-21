
# trix.fmt

The `fmt` module defines classes whose instances format data as 
strings. Constructor parameters are stored and used to customize 
formatting when their `format` or `output` methods are called. 

All classes in the `fmt` package are based on the `fmt.FormatBase`
class, which defines the `output` method and some useful properties
for accessing arguments and keyword-args given to the constructor.
The `output` method relies on a subclass to format given data before
printing it, as `FormatBase` has no `format` method of its own.

There's also a `NoFormat` class, which casts input as a string before
returning or printing.


#### Format Defaults

The `fmt` module defines three constants:

    JSON_INDENT = DEF_INDENT
    JSON_ENCODE = DEF_ENCODE
    FORMAT_SEP = '  ' # default separator for Grid/List items

The `JSON_INDENT` constant describes the default indention for items
displayed by `JDisplay.output()`. It defaults to DEF_INDENT, 2 spaces. 

The `JSON_ENCODE` constant is the default encoding used to format json
text, and is used when no 'encoding' kwarg is specified.

The `FORMAT_SEP` is used by `Grid` objects (and `List` objects, when
they have a vertical title column). It is the default spacing between 
columns, and like JSON_INDENT it defaults to two spaces.


#### Format Features

All formatting classes have `args` and `kwargs` properties which 
return the values given to the constructor. These may be called by
subclasses to determine how to format any data given to the `format`
or `output` methods.

Formatting classes also have a `compact` method, which will zlib
compress the text (after encoding to bytes using the given encoding
value) and convert the compressed value to base64. The `expand`
method is also available to all format classes, to reverse that
process.

Finally, all formatting objects may be called as a function thanks to
the `__call__` method implementation in `FormatBase`.


###### Formatted Strings

Pass a format string to the constructor as you'd provide to python's
`str.format` method. Pass the args/kwargs necessary to complete the
format string when calling `output` or `format`.

```python3
from trix.fmt import Format
f = Format("The sum of 1 + 2 is {0}")
f.output(3)

```

###### JSON Formatters

Pass a string, dict or list (or any object, really) to the json
formatting objects. Unparsable objects can be passed, too, but they're
returned as their string representation (`repr`).

```python3
from trix.fmt.jformat import *
j = JSON()
j.format(dict(a=1,b=9,c=4))
j.output(["BR", 5, 4, 9])

jc = JCompact()
jc.format(dict(a=1, b=[1, 2, 3, 4, 5, 6, 7, 8, 9], c=4))

jd = JDisplay()
jd.format(dict(a=1,b=9,c=4))
jd.output([j, jc, jd])

```



###### Formatted Grids

The `List` and `Table` classes are both variations of `Grid`. The
concept is to split lists in various ways for a more human-readable
result.

All accept a python list (or list-like object); `List` will display
each item veritcally. Grid expects a list of list objects (each 
containing the same number of items). Table takes a flat list and a
'width` kwarg.

```
from trix import fmt
fmt.Table(width=3).output([1,2,3,4,5,6,7,8,9])
fmt.Grid().output([[1,2,3],[4,5,6],[7,8,9]])
fmt.List().output([[1,2,3],[4,5,6],[7,8,9]])

```

The `List` class can also accept a dict, from which row headings will
be taken from the keys.

```
fmt.List().output(dict(one=[2,3],four=[5,6],seven=[8,9]))

```


#### Subclassing Formats

For easy access, all format classes are provided in the `fmt` package
module as `trix.NLoader` objects. 

If you need to extend format classes, base your subclass on the actual
class definitions from the modules that can be found in the `fmt` 
package directory. (List is tucked in under grid.Grid.)


