

# Buffer

The `Buffer` class, defined in `trix.util.stream.buffer`, is based on 
`Stream`. Buffer objects contain a temp file that provides the buffer
after max_size (given by keyword argument, default MAXSIZE = 2**16)
is exceeded.. 

Write data to a `Buffer` using the `Buffer.write()` method, or using a 
`Writer` returned by the `Buffer.writer()` method. 

Read data from a `Buffer` using the `Buffer.read()` method, or using
a `Reader` returned by the `Buffer.reader()` method.

The `read()` and `write()` methods are similar to those of the `fs`
package's `FileBase` classes in that the whole buffer, from beginning
to end, is returned by `read()` or replaced by `write()`.

They're different in that they reset the pointer to zero both before
and after completing their read or write operation.

```python3
from trix.util.stream.buffer import *
b = Buffer()

b.write(b"Here are some bytes.\n")
b.read()

b.write(b"These bytes replace the previous content.")
b.read()

```

The example above shows how the `read` and `write` methods always 
read or write the entire buffer. Because of this, mixing `read()` 
with `Reader()`, or `write()` with `Writer()` must be handled with
great care. See [Buffer Streams](#buffer-streams), below.



#### Create a Buffer

The `Buffer` constructor will (optionally) accept contents as its 
first argument. There are also several important keyword arguments 
that should be understood.

    Pass optional `initialContent` argument as string or bytes, and
    optional keyword aruments:
     
      mode:     Read 'rb' bytes or 'r' unicode;
      encoding: The encoding used to convert to desired 'mode';
      errors:   The 'errors' value for encoding/decoding methods;
      max_size: The maximum size of buffer before tempfile is rolled
                over to a file. (Only works on python 2.6+; otherwise
                Buffer is always associated with a tempfile.) 



#### Using Buffer

Buffer methods accept either byte or unicode strings. It's important 
to understand the parameters required for the input and output you 
need before creating a Buffer object.

Buffered data is always stored as bytes. If you're writing bytes and
want to retrieve bytes, you can simply buffer the bytes and read them
back as they were written. 

```python3
from trix.util.stream.buffer import *
b = Buffer(b"Here are some bytes.\n")
b.read()

```

If the bytes happen to be utf_8 encoded, you can even read them back 
as unicode without having specified the encoding explicitly (though 
this is not recommended for practical purposes).

When unicode text may be involved, it's almost certainly best to pass  
an encoding to the `Buffer()` object's constructor. This way, when you
write unicode, the text will be correctly encoded before being added
to the buffer as bytes. Likewise, when you want to read text, it will
be decoded by the given encoding.

```python3
from trix.util.stream.buffer import *
b = Buffer(encoding="utf_8")
b.write(b"Here are some bytes.\n")
b.read()

b.write("Here is some text.")
b.read()

```

When you need to read bytes, specify mode='rb'.
 
```python3
from trix.util.stream.buffer import *
b = Buffer("Here is some text\n", encoding="utf_8")
b.read(mode='rb')

b = Buffer("Here is some text\n", encoding="cp037")
b.read(mode='rb')

```

Remember: When an encoding has been specified to the `Buffer` 
constructor, the default mode becomes "text mode", rather than
"binary". That is, 'r' or 'w' (rather than 'rb' or 'wb'),
depending on whether data is being read or written.





###### Buffer Streams

The `Buffer` class defines `writer()` and `reader()` methods that 
return `Writer` and `Reader` objects, respectively.

To construct the buffer contents in parts, use a buffer `Writer`. To
read the buffer in parts, use a buffer `Reader`. These objects are
defined in the `trix.util.stream` package. `Buffer` provides both
`reader()` and `writer()` methods to create them.

```python3
from trix.util.stream.buffer import *
b = Buffer()
w = b.writer()
w.write(b"Here are some bytes.\n") # write some bytes 
w.write(b"Here are some more!\n") # append some more bytes

r = b.reader()  # create a Reader
r.seek(0)       # don't forget to start at the beginning!
r.readline()
r.readline()

```

Note that unlike the `Buffer.write()` method, a `Writer` object's
write method writes to the current position in the stream. That's why
the final line of the above example appends its text rather than 
replacing the entire buffer.

Note also that when it's time to read, you must seek to the beginning
of the buffer (or to wherever you want to start reading from).

Here's another example which demonstrates the use of Writer's 
`writelines()` method.

```python3
data = ["Hello!\n", "How are you?\n"]

from trix.util.stream.buffer import *
b = Buffer(encoding='utf_8')
w = b.writer(mode="w")
w.writelines(data)
w.write("I'm doing fine, myself.")

b.read() # read the whole buffer

```

Finally, an example showing a variety of reading methods.

```python
from trix.util.stream.buffer import *
b = Buffer(encoding='utf_8')

b.write("Hello!\nHow are you?\nI am fine.\n")

r = b.reader(mode='r')
r.seek(0)

r.readline()
r.readline()
r.read(5)
r.read()

```



