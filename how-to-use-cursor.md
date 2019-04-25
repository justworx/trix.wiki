

# Cursor Overview

The `trix.data.cursor.Cursor` class provides a fast and easy way to 
iterate over data. The `Cursor` object creates a generator for nearly
any kind of data object you provide.

```python3
from trix.data.cursor import *
c = Cursor([1,2,3])
c.fetch()

c = Cursor({'a':1, 'b':9, 'c':4})
c.fetch()

c = Cursor("Abc\nDef\nGhi\n".splitlines())
c.fetch()

```

#### Using Cursor

Use the `Cursor.fetch()` method to return items one at a time.

```python3
from trix.data.cursor import *

c = Cursor([['1','2'], ['3','4']]) # create a cursor object

c.fetch() # ['1','2']
c.fetch() # ['3','4']

```

`Cursor` steps through the (two) items in this list, returning one 
each time you call `c.fetch()`. Since the items in the given list are
themselves lists, that's what is returned - two lists. When the list
is exhausted, StopIteration is raised.

    >>> 
    >>> from trix.data.cursor import *
    >>> 
    >>> c = Cursor([['1','2'], ['3','4']]) # create a cursor object
    >>> 
    >>> c.fetch() # fetch items
    ['1', '2']
    >>> c.fetch()
    ['3', '4']
    >>> 
    >>> c.fetch()
    <class 'StopIteration'>



###### Fetching Rows

These examples should make it clear that `fetch()` returns data for
each item. However, it may be useful to know that the `fetch` is
actually a property that returns a `Fetch` object which contains the
following properties:

 * v  - returns the fetched value
 * i  - returns the item number or dict key 
 * vi - returns a set containing the (value, item) pair.
 * iv - returns a set containing the (item, value) pair.
 * p  - returns the Param object itself. (Alias: `param`).

Note that the cursor advances only when the `fetch` method's __call__
method is triggered by a call to `Cursor.fetch()`. This allows
flexibility in dealing with each result's data.

For example:

```python3
from trix.data.cursor import *
c = Cursor({'a':1})
c.fetch()
c.fetch.v  # 1
c.fetch.i  # 'a'
c.fetch.iv # ('a', 1)
c.fetch.vi # (1, 'a')
c.fetch.p  # <trix.data.param.Param>

# move forward using the fetch property's __call__ method.
c.fetch()  # StopIteration

```



###### Manipulating Fetched Data

To manipulate data before yeilding, pass a callback function, method,
or lambda via the "use" keyword argument.

The callback will receive argument `p`, a `Param` object from the
`trix.data.param` module. The callback may manipulate the `Param` 
object's value or leave it as-is. 

```python3
from trix.data.cursor import *
c = Cursor([['1','2'], ['3','4']], use=lambda p: p.join(","))
c.fetch() # "1,2"
c.fetch() # "3,4"

```



###### Selective Fetching

The `use` callback must return a values evaluates to True, or the
item will not be included in results. Since `Param.join` returns
self, both items are displayed.

To prevent an item from being displayed, cause a non-True value to
be returned by the callback.

```python3
from trix.data.cursor import *
c = Cursor([['1','2'], ['3','4']], use=lambda p: p.bool('3' in p.v))
c.fetch() # ['3', '4']
c.fetch() # StopIteration

```

It's important to note here that all `Chain` methods return self, 
so after any potential manipulation of a param's value (p.v), self
will be returned (which evaluates to True, which means the current
item will be fetched.

If you want to selectively return only certain items after having
manipulated `p.v`, simply tack a `bool` comparison to the end.

```python3
from trix.data.cursor import *
c = Cursor([1,2,3,4,5], use=lambda p: p.bool(p.v>1 and p.v<4))
c.fetch() # 2
c.fetch() # 3
c.fetch() # StopIteration

```


Here's another example:

```python3
from trix.data.cursor import *
c=Cursor([[1,2],[3,4],[5,6]], use=lambda p: 3 not in p.v)
c.fetch()
c.fetch()

```
In this example, the middle item is ignored because it contains 3.

    >>> c=Cursor([[1,2],[3,4],[5,6]], use=lambda p: 3 not in p.v)
    >>> c.fetch()
    [1, 2]
    >>> c.fetch()
    [5, 6]



#### Use Cursor with File Input

By far, the most important use for `Cursor` is reading large files or
streams from network sources. This is much faster than loading large 
files into memory and then processing.

```python3
from trix.data.cursor import *
from trix.fs.file import *

f = File('trix-test.txt', encoding="utf_8") # create a file
f.write("Abc,Def,Ghi\nJkl,Mno,Pqr\n")

r = f.reader(mode="r") # read the file text
c = Cursor(r)
c.fetch()

r.seek(0) # start at the beginning and try again with a "use" clause
c = Cursor(r, use=lambda p: p.strip().split(','))
c.fetch()
c.fetch()

```

