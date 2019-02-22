
# How to use DBGrid

The DBGrid class makes it easy to manipulate one or more list objects
as though they were SQLite3 database tables. Once populated, DBGrid
lets you query grids - lists of lists - using sqlite3 syntax.

#### Create a DBGrid

Create a DBGrid object by passing keyword arguments to the DBGrid
constructor. Each keyword name becomes a database table whose contents
is the value, a grid.

```python3

from trix.data.dbgrid import *
myGrid = [
  ['id','en', 'sp', 'ro'],
  ['1', 'one','uno','un'],
  ['2', 'two','dos','doa']
]

g = DBGrid(numbers=myGrid)

```

Alternately, grids may be added to a DBGrid by passing a table name 
and a "grid" to the `DBGrid.add()` method.

```python3

from trix.data.dbgrid import *
myGrid = [
  ['id','en', 'sp', 'ro'],
  ['1', 'one','uno','un'],
  ['2', 'two','dos','doa']
]

g = DBGrid("numbers", myGrid)
g.select("select * from numbers").grid()

```

The `DBGrid.add()` method makes it easy to add grids that aren't 
prepended by a list of column name. The optional third argument
`columns`, must be passed in such cases.

```python3

from trix.data.dbgrid import *
myGrid = [
  ['1', 'one','uno','un'],
  ['2', 'two','dos','doa']
]

g = DBGrid()
g.add("numbers", myGrid, columns=['id','en', 'sp', 'ro'])
g.select("select * from numbers").grid()

```

#### Using DBGrid

Use the DBGrid object's methods to select, join, sort, and otherwise 
manipulate the data from any or all tables that have been added.

The following examples show how to manipulate a listing of the trix
package directory to show only certain values ordered in a particular
fashion.

First, build the basic DBGrid objects and set it's tables (in this
case, a single table containing a directory listing of the trix
package directory). Once that's done, display the data as a grid.

```python3

from trix.data.dbgrid import *

q = DBGrid(trix=trix.path('trix').list())
r = q.select('select * from trix')
r.grid()

```

Building on the above, select and display a subset of the columns
and change the sorting of the result set.

```python3

from trix.data.dbgrid import *
q = DBGrid(trix=trix.path('trix').list())
q.select("select name,type,size from trix order by type,size").grid()

```





###### more samples

The dbgrid call method is an alias for the `select()` method.
```
q("select * from trix order by type, mtime desc").grid()

q("select * from x order by type, mtime desc").each(
    lambda r: r[1]=int(r[1])
 ).grid()

q("""
    Select x.name, df.full, x.size 
    from x inner join df on x.type=df.df 
    order by x.type, size desc, name
  """
).grid()

```




