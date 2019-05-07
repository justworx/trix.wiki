
# trix.fs.dir

The Dir class handles listing, searching, manipulation, and otherwise
querying directory contents.


    class Dir(trix.fs.Path)
     |  Directory query/access/manipulation.
     |  
     |  Method resolution order:
     |      Dir
     |      trix.fs.Path
     |      builtins.object



#### Methods

The Dir class properties and methods come in several categories that 
need to be described (and labeled) here.

 * standard methods
 * properties that return data
 * properties that return propx objects
 
I'll have to put some thought into this, and I don't really have the
brain power at the moment, so...

  *** MORE TO COME. NEEDS ATTENTION! ***



###### __getitem__(self, key)

Retrieve item path (string) by offset in directory.

Dir objects can act as lists of the full path to the items inside
the directory to which they point; Dir()[0] returns the full path
to the first item in its directory listing.

```
>>> from trix.fs.dir import *
>>> d = Dir('trix')
>>> d[0]
>>> d[1]
 
```



###### __init__(self, path=None, **k)

Pass an optional file system path. Default is '.'. Kwargs apply 
as to Path.expand().



###### cd(self, path)

Change directory the given path.



###### copy(self, dst, symlinks=False, ignore=None)

This convenience method mirrors `shutil.copytree()` to copy the
directory contents to path `dst`.



###### head(self, path=None, **k)

Return the initial lines of the given file. See help for 
the Dir.headlines() method for details.

Pass kwarg "lines" to specify the number of lines (default: 9)

```python3
from trix.fs.dir import *

d = Dir('trix')
d.head("__init__.py").display()

```


###### headlines(self, path=None, **k)

Returns a proplist containing the top lines from given file path,
which may be a full path or relative to this directory.

Keyword argument 'member' required for archive files (tar, zip).
Optional encoding keyword argument defaults to DEF_ENCODE.
Optional kwarg 'lines' specifies number of lines (default: 9).


###### listlong(self, path=None, **k)

Return extended directory listing as a list of lists, each
containing name, type, size, uid, gid, atime, mtime, and ctime.


###### listshort(self, path=None)

Returns a python list of directory entries at `path`.


###### match(self, pattern)

Return matching directory items for the given pattern.


###### mkdir(self, path, *a)

Create a directory described by path. If appended, additional 
argument (mode) is passed on to os.makedirs().


###### move(self, dst)

Move this directory to path `dst`.


###### mv(self, pattern, dst)

Select contents of this directory that match `pattern` and 
move to `dst`.


###### pathgen(self)

Generator; Yields full filepaths within this directory.


###### read(self, path, **k)

Reads a file or archive member and returns full text.

Keyword argument 'member' required for archive files (tar, zip).
Optional encoding-related kwargs default to encoding='utf_8'.


###### rename(self, name)

Rename this directory. Parents and contents remain unchanged.


###### rm(self, pattern)

Select contents of this directory that match `pattern` for 
removal.


###### search(self, query=None, **k)

Search directories recursively starting at this directory path. 
Return list of all paths, or matching `query` results if given.
See `searchgen` for query options.


###### searchgen(self, query=None, **k)

Walk the directory path yielding results as specified by the
`query` argument.

Valid results are yielded as a dict containing:
 - dir  : current dir path;
 - dirs : list of directories in `d`;
 - files : list of files in `d`;

Result set depends on the value of `query`:
 * When `query` is None, all file system objects contained in the
   `self.path` directory are yielded.
 * When `query` is an `fnmatch` pattern string, only results 
   matching the filepath pattern are included in the 'files' list.
 * When `query` is a callable, the d, dd, and ff arguments are 
   passed for each file system object, and yielded if callable
   returns a result that evaluates to True.

NOTE ALSO: 
When query is an fnmatch pattern string and keyword argument 
`matchcase` is True, fnmatchcase is used instead of fnmatch, so
selection of results will be case sensitive.


###### list

Returns proplist containing extended information on items in this
directory.

When called as though it were a method, this property returns
a list of lists - the items in this directory.

```
import trix
trix.path().list()  # returns list of directory items

```

When called as a property, it returns a propgrid object that
features additional properties and methods for manipulating and
displaying data from the directory listing.

```
import trix
plist = trix.path(trix.innerfpath()).list
plist.grid()
```

See `help(Dir().ls)` for more details.


###### ls

Returns proplist containing names of files in this directory.


When called as though it were a method, this property returns
the list of items in this directory.

```Dir().ls() # returns list of items in this directory```

This property actually returns a proplist containing the 
directory listing. See `help(Dir().ls)` for more options.


###### paths

Return proplist containing the fullpath of each item in this
directory.

```python3
import trix
trix.path(trix.innerfpath()).paths()
trix.path(trix.innerfpath()).paths.list()

```




