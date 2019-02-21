
# trix.fs

The `trix.fs` package supports a variety of features related to files
and directories, including the reading and writing of compressed and
plain files as well as tar and zip archives.

The `Path` class provides features related to file system paths, but
also includes methods to access, manipulate, read, and write files 
through "wrapper" objects for the available file types. It is the base
class for all classes defined in the `fs` package, so every class in
the package has access to its properties and methods.

The `FileBase` class is a super for a variety classes that facilitate
the reading, writing, and control of files. With the exception of
`Archive`, all subclasses of `FileBase` are referred to as "wrapper 
classes". Any object of a wrapper class may be called a "wrapper". 


#### File Class Hierarchy

    FileBase
     + Archive
        + Zip
        + Tar
     + File
        + BFile
           + Bzip
           + Gzip


As shown above, FileBase subclasses fall into two categories - archive
and file classes - each of which has a core set of properties, methods
and characteristics.

The abstract `Archive` class is the super for the `Zip` and `Tar` 
wrapper classes. The `File` class is the super for all other file
wrappers.


#### Common Characteristics

Some methods and characteristics are shared across all `FileBase` 
subclasses (though some may not be in FileBase itself).


###### Construction

`Path`, `Filebase`, and its subclasses require a `path` as the first
constructor argument and accept all keyword arguments, ignoring any
that don't pertain to the action at hand, or storing them for use
later in the object's operation.

The constructor of all subclasses of `Path` (and therefore `Filebase`)
accept the "affirm" keyword argument to specify an action to take if
the specified file or directory does not exist. Valid values for the
"affirm" keyword argument are:

    * checkpath # DEFAULT; raise if parent path does not exist.
    * checkfile # raise if `path` doesn't specify an existing file.
    * checkdir  # raise if full given path does not exist.
    * makepath  # create parent path as directory if none exists.
    * makedirs  # create full path as directory if none exists.
    * touch     # create a file at the given path if none exists.
    * None      # pass None to supress validation


###### Parameters

For all `FileBase` subclasses, the optional `mode` parameter strictly
determines whether returned data should be bytes or unicode text. Any
time the `mode` contains 'b', bytes will be returned. Otherwise, the
bytes will be converted to unicode (or, failing that, the appropriate
exception will be raised).

When mode is not given, it defaults to text mode when an encoding is
present, otherwise bytes.

All `FileBase` subclasses also accept encoding-related params that
allow manipulation of data written to or read from a file. However,
characteristics such as this are not necessarily implemented in a
uniform fashion. For example, encoding-related keyword arguments are
accepted by the constructor of `File` and all its subclasses, but the
Archive-based constructors would ignore them. Since each archive 
member may receive bytes in a different encoding (or none at all), 
archives allow `mode` and encoding-based parameters only in their 
reading and writing methods.

These parameters are respected by all `FileBase` subclasses and are
reflected in the values they read, write, and return.


###### Common Methods

Finally, in addition to the methods defined in its `Path` base class,
`FileBase` defines the following methods which all subclasses can make
use of:

    1. `copy(path)` # make a copy of this file at the specified `path`
    2. `move(path)` # move this file to the specified `path`
    3. `rename(nm)` # rename this file in place
    4. `remove()`   # remove this file from the filesystem


#### File-based Class Characteristics

Wrappers based on `File` - that is, `BFile`, `Bzip`, and `Gzip` - 
represent plain or compressed files. These objects include methods for
opening, reading, and writing their respective file type. Some may 
include additional methods for specialized handling of superclass
implementations (such as Gzip's `touch` method).

    * open    # used internally to open files; returns file pointer.
    * read    # read and return the entire file's contents
    * write   # replace the file's contents with the given data
    * reader  # return a stream-like `Reader` object
    * writer  # return a stream-like `Writer` object

The use of these methods does not correspond to that of the methods of
a file pointer returned by system file-opening functions. There's no
need to call `open` before using the other methods. It's there if you
want an actual python file stream object, but the other methods don't
depend on you having called it first; they call it themselves, passing
arguments necessary to the parameters (mode/encoding) given them.


###### File Examples

The following example shows how to create, write to, read from, and
rewrite files. 

```python3

from trix.fs.file import *
f = File('test.txt', encoding="cp037", affirm="touch")
f.write("Hello, World!\n", 'w')

f.read('rb') # read the file as bytes
f.read('r')  # read the file as unicode

r = f.reader() # use a reader to read lines
r.readline()
r.readline()

w = f.writer() # writing can be done bit-by-bit with a Writer.
w.seek(0)
w.write("Goodbye cruel world!\n")
w.flush() # you must flush data from the stream to the file

r.seek(0) # don't forget to go back to the start
r.read()

```

The class used in the example above is `File`, but it could as easily 
have been `BFile`, `Bzip`, or `Gzip`. The calls are the same - only 
the class created need change.


#### Archive-based Class Characteristics

Classes based on archive wrap files that contain other files. Files
stored in an archive are called "members" or "member files". All
Archive-based classes will have a `members` property and a `names`
property. The `names` property returns a list of member names. The
`members` property returns data specific to the member class.

Archive-based wrappers share the `writer`, `reader`, `write`, and 
`read` methods, which work much like those of the File-based wrappers
but require `member` argument string - the name of the member to read 
or write.

To create a new archive member, simply `write` it, or use a `writer`
to construct it. Archive members may be deleted py passing the member
name to the `delete` method. You can save changes to the archive any
time by calling the `flush` method. 


###### Archive Examples

This example demonstrates the use of Zip and Tar wrappers. As with
the above example, either could be used as shown.

```python3

from trix.fs.tar import *
f = Tar('test.tar.gz', affirm="touch")

f.write("Hi_Earth", "Hello, World!\nHow are you?\n")
f.read("Hi_Earth", mode='r')  # read as unicode
f.read("Hi_Earth", mode='rb') # or read as bytes

r = f.reader("Hi_Earth", mode='rb')
r.seek(0)
r.readline()
r.readline()

f.flush() # save changes

w = f.writer("Poetry", mode="r")
w.write("This is a test line.\n")
w.write("This is another.\n")
w.write("If you don't like it,\n")
w.write("Complain to your MOM!\n")

print (f.read("Poetry"))

f.delete("Hi_Earth") # delete the Hi_Earth member

f.flush() # and save again.

```

Note that `Archive.flush()` is called automatically when an `Archive`
object is deleted. However, there is a set of "undo" methods that can
be used to backtrack when necessary.

 * undelete(member) - removes `member` from the deletion list
 * unwrite(member)  - removes changes specified for `member`
 * revert(member)   - remove both deletion and changes for `member`
 * revert()         - remove all deletions and changes.

These methods can remove changes only up to the last call to `flush`.


