
# propx

The propx set of classes wrap objects in such a way as to provide
convenient, consistent access to methods that might be useful for
manipulation and/or display of the given data.

All propx objects are based on the `propbase`, from `trix.util.propx`,
giving any propx object access to a basic set of methods and
properties. 

Pass any object to the `trix.propx()` classmethod.

```python3
import trix
px = trix.propx([1,2,3])

```

The returned value is fitted to a `propbase` subclass that best 
matches its type. Eg., given a list, `trix.propx()` will return a
`proplist` object.

Currently, the following propx types exist:
 * propbase - basic features usable by most, if not all, types
 * propiter - filters and other iteration-related methods
 * propseq  - pretty much just a propiter
 * propstr  - covers string-related methods, conversions
 * proplist - list-related features; join, unique, extend, merge;
 * propgrid - defined in proplist; represents a list of lists of
              equal length.
 * propdict - covers a few (very few) dict methods


Here's the inheritance hierarchy:

    propbase
     |_propdict
     |_propiter
        |_propseq
           |_propstr
           |_proplist
              |_propgrid





#### propbase

The propbase class defines the following data descriptor properties:

 * o - the object held by the propbase constructor.
 * a - any args given to the propbase constructor.
 * k - any keyword args given to the propbase constructor.
 * T - the type of the resulting propbase object - one of the types
       listed above, eg., propiter, propgrid, etc...
 * To - The type of property `self.o`.


Here we should note: Some situations require that the propx object
create its held value (`o`) sometime after the propx object itself 
has been created. In such cases, `self.o` will not be created until 
first call to one of the properties listed above. This is handled
transparently, and there's no need to do anything about it unless you
intend to create your own propbase subclasses.


The propbase class defines the following callable properties and
methods:



###### jparse

The `propbase.jparse` property returns a propx object that results 
from JSON text having been parsed. Eg, If the json represents a list,
the result will be a `proplist` object containing a python list as
it's (self.o) value.

```python3
trix.propx("[1,2,3]")            # <trix/propstr str len=7>
trix.propx("[1,2,3]").jparse     # <trix/proplist list len=3>
trix.propx("[1,2,3]").jparse.o   # [1, 2, 3]

```

Note the progression in the three examples above. The first line,
`trix.propx("[1,2,3]")`, returns a `propstr` object that actually
contains the text "[1,2,3]". In the second line, the `jparse` property
returns a new propx object - the `proplist` containing the parsed
result of the JSON text. Finally, line three returns the real result
we'd be looking for: the object represented by the original text.

The examples in this document proceed in a similar manner, attempting
to demonstrate this same sort of progression. Hopefully, this will
make the process of learning to use the propx objects easier.



###### display

Display `self.o` using the trix.display() method. Default params 
`f='JDisplay'` means a human-readable json structure is displayed by 
default, but accepts any parameter set as `trix.display()`.

```python3
trix.propx("[1,2, 3]").display()                    # "1,2, 3"
trix.propx("[1,2, 3]").jparse.display(f='JCompact') # [1,2,3]

```



###### json and jcompact

Convert `self.o` to json text.

```python3
trix.propx([1,2,3]).json()     # '[1, 2, 3]'
trix.propx([1,2,3]).jcompact() # '[1,2,3]'

```

The `json()` method will accept format parameters, Eg., f="JDisplay",
for any case in which you might want either compact or display style
strings of json.


```python3
trix.propx([1,2,3]).json(f="JCompact")   # '[1,2,3]'

```



###### param, cursor, and pdq

The Param, Cursor, and `pdq.Query` objects may be of use in many
situations. These classes accept most (if not all) data types and,
for those who appreciate their qualities, can be a really helpful
tool.

Return values are of the class specified (or pdq.Query, in the case 
of pdq), so these would be terminal values, with regard to chaining
calls.

```
c = trix.propx([1,2,3]).cursor(use=lambda p: p.v>1)
c.fetch() # 2
c.fetch() # 3

```

For reference, see:
 * [How to use Cursor](/how-to-use-cursor)











#### propiter

The `propiter` class provides rudimentary methods used by `propseq`,
`propstr`, `proplist`, and even `propdict` to some degree. The basis
of `propiter` is a set of methods that manipulate or filter the items
of any iterable object.



###### property - gen

Returns a generator for `self.o`.

```python3
import trix
g = trix.propx(iter([1,2,3])).gen
for x in g:
  print(x)

```



###### property - sorted

Return a proplist with sorted content.

```python3
import trix
trix.propx(iter([1,3,2])).sorted.o

```



###### property - reversed

Return a proplist with reversed content.

```python3
import trix
list(trix.propx(iter([5,4,9])).sorted.reversed.o)

```



###### each()

Perform some action on each item. The `each` method will receive a `Param` object containing the propx `o` object, so in the example below `p.v` is the same as the `propx.o` value.

```python3
import trix
trix.propx(iter([1,2,3])).each(lambda p: p.output(p.v))

```


###### select()

Create a new propx object by selecting "this" propiter's items, potentially altering each. The argument `o` in the example below represents the value of each item contained in the propx object's `self.o` value, stored in a data `Param` object.

```python3
import trix 
p = trix.propx(iter([1,2,3]))          # create a propiter for list [1,2,3]
q = p.select(lambda p: p.set(p.v * 9)) # select to a new propx object `q`
list(p.o)                              # p.o remains unchanged
list(q.o)                              # q.o is an altered (*9) copy

```

It's important to note here that while object `p` is a propiter, the
result of selection will be a `proplist` object in this case. The
select method builds a list which contains a list of selected results.

This means the `o` values of each will be of different types. While
`propiter.o` returns an iterator, `proplist.o` will return a list.


###### grid

Display object as a grid. (See `fmt.Grid`).

```python3
import trix
trix.propx([[1,2],[3,4]]).grid()

```


###### list

Display object as a list. (See `fmt.List`).

```python3
import trix
trix.propx([1,2,3]).list()

```

###### table

Display object data in tabular format. Specify table width using the
`f` keyword argument. (See `fmt.Table`).

```python3
import trix
trix.propx([1,2,3,4,5]).table(w=3)

```



##### filters

The remaining propiter methods cover functions from itertools and a
few other useful filtering/selection functions.

The `map` and `zip` methods require calling conventions of python3,
regardless of whether you're using python 2.7.x or 3.x.x, so as to 
insure consistency in code and (more importantly) behavior across the 
supported python versions.

The remaining methods cover a selection of useful itertools functions.
Each requires either a set of arguments consistent with the required
arguments of the itertools function of matching name. However, the
argument order for propiter may not match that of the corresponding
itertools functions: The `propiter` filter methods *always* require that
the callable or value required by the corresponding itertools function
come first. Any iterable argument required by the corresponding itertools
function will default to `self.o`, so in most cases only a callable is
needed as the argument. Of course, certain of the itertools functions
require other argument types.


Available itertools functions are:
    map, zip, filter, filterfalse, chain, cycle, dropwhile,
    permutations, starmap, and takewhile.
    
When running python3, the `itertools.accumulate` is also available.

Other filtering methods (not of itertools) include:

    fnmatch and fnmatchcase

See python's itertools and fnmatch module documentation for more
information.











#### propseq

The `propseq` class adjusts certain methods from `propiter` making 
them more suitable to subclasses. The `__repr__` method is appended 
with a length specifier; `__setitem__` is added as a method and the
`__getitem__`, sorted, and reversed methods are adjusted so that return
values and internal types are appropriate to the class.











#### propstr

The propstr class adds a `lines` property that returns split string 
lines, and a (terminal) `scan` method that returns a data module
`Scanner` object loaded with the current text.

Note, there are a lot of potential additions to this class that will
(hopefully) come in time.












#### proplist and propgrid

Everything `proplist` currently does is handled by super classes, so
it's pretty much just a placeholder; It's what gets created when the 
given object `o` is a list.

However, the propgrid class provides some really cool features that
are well worth discovering.

The `propgrid` class overrides certain `propbase` methods so as to
separate what might potentially be the "header" in a grid from the
data portion of the grid. The additional keyword argument "header"
may be passed to the `propgrid` constructor so as to specify the
proper set of column headings when a list consisting purely of data
items is passed as the constructor argument `o`. When the "header"
kwarg is not provided, the first row in the list is taken as the
list of column headings.

Additional properties `header` (and it's alias `h`) are generated
in either case, and the `has_header` property (alias `hh`) specifies
whether the first column consits of column headings. These properties, 
howerver, are useful only internally (and for debugging cases where 
the result you get is maybe not as expected).

The `propgrid` class also overrides the `propiter` implementation of
the `gen` property so as to include the column heading row. Be sure
to exclude the first item in cases where you want only the rows of
data.

The real reason for the propgrid class is to implement the `grid` and
`dbgrid` methods.




###### grid method

The `propgrid.grid` method displays data in a tabular format using 
the `fmt.Grid` class to present a grid within in terminal. Of course,
results may vary depending on the width of the data and the width of
the terminal. However, it can be a fairly useful tool for examining
data grids of appropriate width.

I plan also to create a Screen object that will provide a better 
presentation in the terminal, though it may take a while for me to 
figure out all the required "curses" concepts.

```python3
import trix
trix.npath().list.grid()

```




###### dbgrid method

The `propgrid.dbgrid()` method allows us to massage dbgrid data in a
temporary sqlite3 table before presentation.


```python3

import trix
p = trix.npath()        # get the path to the trix directory
pl = p.list             # get the directory listing
pg = pl.propgrid        # create a propgrid object from the listing
tt = pg.dbgrid("list")  # create a temp table "list" with the listing

r = tt("select * from list order by type, name") # reorder the rows
r.grid()                                         # display the data

```

It should be pretty easy to see how much fun this is going to be once
you get the hang of it. Here's the whole of the above done using a
minimum of lines:

```
import trix
trix.npath().list.propgrid.dbgrid("x")("select * from x order by type,name").grid()

```
In this example, trix.npath() provides the `fs.Path` object, which provides the `list`
property, which returns a `proplist` object that gives access to the dbgrid constructor,
which allows a execution of a query to sort the data then returns itself (the propgrid),
so that you can call the `grid()` display method.

Very simple, very easy!









#### propdict

The `propdict` class is pretty minimal at the moment. I suppose there
are tons of useful features that could be added - I just haven't had
time to think of them yet.

Meanwhile, it does cover cases in which a dict-like object is passed
to `propx()`, so that's a start.

Use the `keys()` method to get the dict keys as a list.

There's also a `__getitem__` and `__setitem__`. I'll try to fill it out
as time permits.







