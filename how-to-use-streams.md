
# Streams

The purpose of streams is to provide a common interface for dealing
with objects that read and write data.


#### Stream Use

Stream-based objects hold their stream, manage their encoding-related
issues, provide a set of features for reading, writing, and working
with stream data, and clean themselves up when finished.

Stream use is divided into two areas: Read data with a `Reader` and
write data with a `Writer`. Both these classes are based on Stream, so
properties `stream` and `mode` give access to the contained stream
(or other producer/consumer of data) and the mode - bytes or unicode - 
that the stream produces/consumes.

The Stream object is based on EncodingHelper, so the `ek` property and
other methods for applying, extracting, and otherwise using any
encoding-related keyword arguments (as provided to the Stream object's
constructor) are available.


###### Creating Streams

All objects based on fs.File provide a `reader` and a `writer` method
to allow easy creation of a Stream object to read or write data. These
methods typically select defaults for mode and encoding, though tight
control may be provided in most cases using keyword arguments.


###### Stream Input/Output

It's important to understand that the `mode` and `encoding` kwargs
control the type of data expected or consumed by the resulting Stream
object (despite that in some cases mode is forced to work internally
with bytes only). Generally speaking, a "mode" that contains 'b' will 
force the internal production of bytes rather than unicode. This is
important for classes that can read and write only in bytes (eg, Zip, 
Bzip, BFile, etc...)

Providing an "encoding" specification causes Writer and Reader stream
objects to translate the encoding from and to bytes before returning
or writing them to the contained stream. The following table shows the
type of data strings produced or consumed with various combinations of
"mode" and "encoding".

    MODE  ENCODING      I/O      NOTE 
    'r'                 unicode  decode with DEF_ENCODE
    'r'   encoding=enc  unicode  decode with <enc>
    'rb'                bytes    bytes are returned
    'rb'  encoding=enc  unicode  bytes are decoded after reading
    'w'                 unicode  encode with DEF_ENCODE
    'w'   encoding=enc  unicode  encode with <enc>
    'wb'                bytes    bytes are written
    'wb'  encoding=enc  unicode  bytes are encoded before writing

Using the "mode" and "encoding" kwargs as specified here allows exact 
specification of the type of data to be written to or read from a 
stream.

    NOTE: Typically, the lack of a mode specification will result in
          a default determined by the existence of an `encoding`. If
          `encoding` is not specified, it's usually taken to mean that
          the mode should be binary. Otherwise, `mode` will default to
          "text" mode (eg., "r" or "w"). Of course, this is not the 
          case for objects that deal with binary-only streams where
          mode must always be binary.


###### Writing to Streams

Writer methods accept either bytes or unicode (not both). The first 
write determines which type will be expected by subsequent writes.

Regardless of the given data type, Writer methods produces data to the
output stream as determined by the "mode" and "encoding" provided to
the constructor. (See the table under "Stream Input/Output", above.)

Writer objects feature `write` and `writelines` methods that may be
used exactly as their corresponding stream would be used. Pass byte or
unicode strings to `write`, or a list of such strings to `writelines`.

```python
from trix.util.stream.writer import *
w = Writer(open('example-file.txt', "w"))
w.writelines([u"Hello, World!\n", u"How are you?\n"])
w.write(u"I hope you're feeling groovy!\n")
w.flush()

```


#### Reader

All `Reader` objects provide the following methods for reading data:

 * lines    - a line generator much like that of the enclosed stream
 * read     - read all (or a given amount) of data from the stream
 * readline - read data through the next line-ending on the stream

Specialty subclasses may also provide alias methods that match the 
naming of methods in the python module that defines their data 
production/consumption classes.


###### Reading from Streams

Reader objects contain a `lines` property that returns a generator of
lines which works similarly to the `lines` property of the stream they
contain (but with data production manipulated by the "encoding" and
"mode" values given to the constructor).

```python
from trix.util.stream.reader import *
r = Reader(open('example-file.txt', "r"))
r.readline()
for line in r:
  print (line)

```

Reader classes provide `read` and `readline` methods that mirror the 
function of the stream they contain (but always with the application 
of "mode" and "encoding" to the returned values).

Note that, as with reading directly from a raw stream, partial reads 
of a line by the `read` method or other manipulation of the pointer 
(such as by using `seek`) will often cause partial `readline` or 
`lines` results on the next use.

