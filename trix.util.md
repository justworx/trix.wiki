

# trix.util

The `trix.util` package contains a variety of modules and packages
that don't necessarily fit specifically in any one of the other trix
packages. Some are extremely short, and a few containing nothing but
import statements. Several are complicated, extensive, and contain a 
fair number of submodules. Some are interdependent, while others don't
import any other code at all. There's little that ties them together
in conceptual terms, so they're categorized as 'utilities'.




## trix.util.bag

The Bag class is read as though it were a dict object, but is 
populated a bit differently.

Create a Bag by passing a type int or list to the constructor. Bag
allows addition of numeric values using the add() method.

```python3
from trix.util.bag import *
bint = Bag(int)
bint.add("ct1", 8)
bint.add("ct1", 1)
bint['ct1']

blist = Bag(list)
blist.append("terms", "foo")
blist.append("terms", "bar")
blist["curses!"]

```




## trix.util.bom

The bom module is an example of a simple util module. It contains one
function: `testbom()`. It can currently detect the byte order mark of
bytes encoded in "utf_32", "utf_16", and "utf_8_sig" encodings.

```python3
from trix.util import bom
b32 = "Abcdefg!".encode('utf_32_le')
bom.testbom(b32)
```

    >>> b32 = "Abcdefg!".encode('utf_32_le')
    >>> bom.testbom(b32)
    'utf_32_le'
    >>> 




## trix.util.callx

The callx class facilitates the querying, manipulation, and display of
data returned from os processes.

Note that the return values for most callx methods are wrapped in a
propx object. See [propx](#trixutilpropx)

Here's a simple example of the use of the `callx` class.

```python3

from trix import *
ps = trix.callx("ps") # propx: return value of system call "ps"
ps.text()             # convert the bytes to text and return result
ps.text.lines()       # convert to text, then splitlines
ps.text.lines.list()  # convert to test, splitlines, then display list

```

In the example above, callx queries the (Linux) operating system for 
a list of running processes, and gives examples of how to use the
result, `ps`, to view and massage result data using the  `ps` object's
methods.

#### callx with trix command-line handlers

Pass arguments using kwarg "cline" to easily access trix command
line handler results.

```python3

from trix import *
cx = trix.callx(cline="echo Phoo Bear!")
cx.text()
cx.data()

```

In the example above, the "echo" command line handler returns the
text "Phoo Bear!". Calling the `cx` result object's data property as
a method returns a list containing the (json-parsed) result of the 
query.

Most callx methods return propx obects, Eg., proplist, propstr,
propdict, etc... These objects may be strung along from one to the
next, providing an easy way to massage data as needed. 

#### more complex callx queries

```python3

from trix import *
ps = trix.callx("ps")
ps.data.lines.o

trix.callx("ps -u").data.lines.o
trix.callx("ps -u").data.lines.select(lambda x: x.split(maxsplit=10)).o
trix.callx("ps -u").data.lines.select(lambda x: x.split(maxsplit=10)).grid()

px = trix.callx("ps -aux").data.lines.select(lambda x: x.split(maxsplit=10))
pg = px.propgrid()

```

The propx objects provide a powerful set of methods which, once you've
learned their use, can really speed up the process of massaging data 
to get just the results you need.


```python3

from trix import *
px = trix.callx("ps -aux").data.lines.select(lambda x: x.split(maxsplit=10))
px.propgrid.dbgrid('ps').select("select * from ps order by TIME desc").grid()

```

See also:
 * [How to use DB-Grid](/justworx/trix/wiki/how-to-use-dbgrid)



## trix.util.compenc

The compenc module provides classes for encoding bytes to base16, 
base32, base64; for zlib and bz2 compression; for "compacting"
and "expanding" bytes - a combination of zlib-compression and base64
encoding. Note that `compacting` bytes is not necessarily to make a
base64 string smaller, but to make it as small as possible while 
keeping it the data it contains portable (in base64 format).

Defined classes are `b64`, `b32`, `b16`, `hex` (binhex), `zlib`, and
`bz2`. Each contains an `encode` and a `decode` method. The `b64`
class also contains `sencode` and `sdecode` for standard base64 and
`uencode` and `udecode` methods for url-safe base64.

Compacting and Expanding are done with functions `compact` and 
`expand`.

```python3
from trix.util.compenc import *
b = b64.encode(b"Hello, World!")
print (b, '=', b64.decode(b))

b = compact(b'{"json": "is fun to compact"}')
print (b, '=', expand(b))

```




## trix.util.enchelp

The `EncodingHelper` class is base to many `trix` package classes.  

When you pass encoding-related params ("encoding" and "errors") in a
config dict or by keyword arguments, all encoding-aware trix objects
pass those params upward to EncodingHelper for validation, storage, 
and use in some convenience methods.

EncodingHelper is intended mostly for internal use, implementing 
commonly needed encoding-related tasks.See the python help for more 
information.

For more information:
[How to use EncodingHelper](https://github.com/justworx/trix/wiki/how-to-use-enchelp)




## trix.util.encoded

The `Encoded` class holds byte data. It's main purpose is to search
the bytes it holds looking for an charset or encoding specifier. It
also checks for BOM (calling the `trix.util.bom` module) and provides
a `reader()` method for streaming the bytes.




## trix.util.jenc

Defines the `JSONDisplay` class, used internally to convert objects 
in python structures (eg., `dict`, `list`, etc...) to a string 
representation when being parsed to a JSON string; protects against
fatal parsing errors by converting unexpected objects to their string
representation.




## trix.util.lineq

The `LineQueue` class is used by sockets to collect stream data and
queue it into lines that may be accessed safely after being completely
read to their trailing CR/LF ending.

LineQueue can be useful for situations in which you're receiving text
in chuncks not necessarily ending on new-lines.

```python3
from trix.util.lineq import *
q = LineQueue(encoding='UTF_8')
q.feed("This is a text line\r\nThis is anot")

q.readline() # "This is a text line\r\n"
q.fragment   # "This is anot"

q.feed("her\r\nIf you don't like it\r\n")
q.feed("Complain to your mom!")

q.read()     # ["This is another \r\n", "If you don't like it\r\n"]
q.fragment   # "Complain to your mom!"

```

Notice that calling the `fragment` property does not advance the 
position of text that will be added to lines to be read. This
property is available so that any unterminated or improperly 
terminated text may still be accessed.




## trix.util.loglet

The `Loglet` class logs any given data object to a file in display
JSON format. It's primary purpose is for debugging the trix library.
It is especially useful when debugging across processes, as it does,
by default, create a new file for each process - each appended with
the process-id.

The loglet can be accessed throughout the package by using the 
`trix.log()` method. Simply pass `trix.log()` any data you want to
track.

Use the trix.Logging class variable to control log output.
-1 = Print log messages
 0 = Suppress log messages
 1 = Log to the file indicated by DEF_LOGLET




## trix.util.mime

The `Mime` class is used by Path (and, so, by all `fs` module classes)
to determine the type of file wrapper to use when opening a file with
the `reader()` or `wrapper()` methods.

```python3
from trix.util.mime import *
m = Mime('test.txt')
m.guess

```

    >>> from trix.util.mime import *
    >>> m = Mime('test.txt')
    >>> m.guess
    ('text/', None)




## trix.util.network

The `Host` class provides a variety of useful, or at least interesting,
information realted to the network connection of the computer on which
python is running. Use the `Host.display()` method for a visual.

`Host` also provides a rudimentary `portscan()` method that can be 
used to make sure servers and remote processes exited cleanly. (Note:
it runs a bit slowly, and this probably won't change since it's main
purpose is debugging.)

```python3
from trix.util.network import *
h = Host()
h.display()
h.portscan()

```




## trix.util.open

The `Opener` module is used internally to select the best file opening
method for the currently-running python version. The fs.file module
uses it for opening files.




## trix.util.process

This module defines the `Process` class, which is created by the
`trix.process()` classmethod, described in the `trix.md` doc file.

[process classmethod](https://github.com/justworx/trix/wiki/trix#process-classmethod)






## trix.util.propx

A "propx" object is an object based on the `PropBase` class from the `trix.util.propx` package. Many object methods in the trix package return results as propx objects. The propx set of classes make manipulation and display of return values easy by providing a consistent set of methods tailored to a small set of basic data types, including list- and dict-like objects, sequences, and iterators. Other data types are wrapped in PropBase, which provides a set of methods that may be useful for analyzing or manipulating any python object.

The `trix.propx()` classmethod gives you quick access to a propx wrapper when needed. These wrappers provide a huge set of filtering, manipulation, and display methods that put results at your fingertips. Even complicated result manipulations can become easy once you get the hang of using propx objects.

The following set of simple examples shows some of the scope of propx usage:

```python3
import trix

trix.propx([[1,2],[3,4]]).o        # the `o` property returns the wrapped value
trix.propx([[1,2],[3,4]]).grid()   # simple display methods are all available
trix.propx([1,2,3,4]).table(w=2) 
trix.propx(["one","two"]).list() 

trix.npath().list.grid()
trix.callx("ps").data.grid()
```

See [How to use propx](/how-to-use-propx) - currently under construction -
for more details.






## trix.util.runner

The `Runner` class is the base for all classes that need to operate
on a loop, either threaded, in a remote process, or in the main thread.
It implements the connection to the main thread when running in a
remote process, and supplies the basic, rudimentary responses to 
queries from the controlling process.

Runner is made to be subclassed. Alone, it really serves no purpose,
but when its `io()` method is overridden, tasks that must be repeated
any number of times become easy to implement.

```python3

from trix.util.runner import *
class MyRunner(Runner):
  def io(self):
    # do an important task
    self.output( str(time.time()) )

r = MyRunner(sleep=5)
r.start()

r.shutdown()

```




## trix.util.signals

Manage multiple signal objects.

The `Signals` classmethods let you set handlers perform actions when
various signals are detected. Pass a signal identifier (an int, or
the one of the enums from the python `signal` module, if enums are
available) as the first argument to the `Signals.add` classmethod.
The second argument must be a callable object of any kind.

    
    from trix.util.signals import *
    
    # define and add a callable
    fn = lambda s,f: print(" SHAZAM! ")
    
    # pass the signal value and the callable
    Signals.add(2, fn)
    
    # Ctrl-c to test that the signal-handler works
    
    # to remove, pass the signal int value and the callable
    Signals.rmv(2, fn)
    
    # Ctrl-c to test that the signal was removed
    

Signals consists purely of classmethods that handle Signal objects
globally. It must be preconfigured in the main thread. Signal 
handlers can not be set anywhere but the main thread. Setting a
signal handler outside the main thread will result in failure and
will probably disrupt all signal handling.

INSTRUCTIONS FOR USE:
 * Call classmethod `add` passing int `signal` and a function,
   method, or other callable to be triggered when the specified
   `signal` is detected.
 * Use classmethod `rmv` to remove the signal when the target 
   should	no longer receive notification of this signal.




## trix.util.streams

The streams package defines three stream types:
 * Reader - reads text from a given stream
 * Writer - writes text to a given stream
 * Buffer - buffers text (to a file if necessary)

Streams are an important part of trix, so please read and understand
their use, here:

[How to use Streams](https://github.com/justworx/trix/wiki/how-to-use-streams)




## trix.util.urlinfo

The `urlinfo` class parses a given `url` string.

```python3
ui = urlinfo("http://example.com:8080/path/file.html?q=a")
trix.display(ui.dict)

```

The urlinfo class is primarily a support tool for networking classes.
See help(trix.util.urlinfo) for more details.




## trix.util.wrap

Wrap is used internally to facilitate calling of object methods from
text entered in the Console. It may be useful for other purposes.

To create a "wrapped" object, pass the object to Wrap's constructor.
Pass the names of object methods, properties, and attributes to
access them, or simply use dot-notation if that's more convenient. 

```python3
from trix.util.urlinfo import *
from trix.util.wrap import *
w = Wrap(urlinfo("ftp://ftp.unicode.org/Public/12.0.0/ucd/")
w('scheme') == w.scheme # True

```


## trix.util.xcsv

Imports the python2 or python3 csv library, as appropriate.




## trix.util.xjson

Imports python's `json` library and defines the `JSONDisplay` class,
a JSONEncoder that handles any unparsable type (during conversion of
an object to json text) by returning the unparsable object's repr()
value.




## trix.util.xinspect

Covers the python `inspect` module.

I guess an important thing to remember here is that the object
you pass to init determines the values that are available in
Inspect results. If you pass a module, all its functions and
classes and methods will be available; If you want only the 
functions and methods of a specific object/class, you must pass,
only that.

```python3
from trix.util.xinspect import *
from trix.util.lineq import *
ii = Inspect(LineQueue())
ii.methods.keys()
ii.properties.keys()

```




## trix.util.xiter

Cross-version iterator, supports calling conventions for python
versions two and three.

```python3
from trix.util.xiter import *
xi = xiter("Abcd")
xi.next()
next(xi)
''.join(xi)

```




## trix.util.xqueue

Imports the correct version of the python module that defines Queue.

