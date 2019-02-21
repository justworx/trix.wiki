
## trix.util.enchelp

The EncodingHelper class is a base class for many trix classes. It
provides methods for storing, validating, and using python's encoding
features.

It's use is generally "behind the scenes" as a basic service to other
classes, but if you need to make use of it's features, here's how!


### `EncodingHelper` constructor

Pass encoding-related keyword arguments `encoding` and `errors` to the
`EncodingHelper` constructor. 

An optional `strict` kwarg may be given to restrict the value of the
`encoding` kwarg to only:
 1. Values described in python documentation (and defined in the
    `enchelp.ENCODINGS` list)
 2. Values from the `encodings.aliases.aliases` dict.

When strict is False (the default), an attempt is made to identify the
given encoding even when it doesn't match the strict set of accepted
values. In such cases:

 1. The given encoding string is forced to lower-case;
 2. Any "-" is converted to an underscore ("_");
 3. The encoding is sought in the encodings.aliases aliases dict;
 4. If there's still no match, a copy of the encoding is created, all
    "_" and "." characters are removed, and another attempt is made
    to find a match in the (likewise altered) values of the aliases
    dict.


```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding="utf-8", strict=True) # ValueError!
eh = EncodingHelper(encoding="utf-8")              # encoding adjusted
trix.display(eh.ek)
```




#### `EncodingHelper` properties/methods


##### `ek` property

Return dict with default 'encoding' and 'errors' values as given
to this object's constructor.



##### `encoding` property

Default encoding, as given to the constructor.


##### `errors` property

Default errors value, as given to the constructor.


##### `strict` property

The "strictness" value, as given to the constructor.

When True, given encodings must exactly match a python encoding or 
encoding alias. Otherwise, validation will try to include matches 
close enough to be certian of their intended value.


##### extractEncoding(self, k):

Remove and return encoding and errors from dict `k`, with results
from self.ek as defaults.

 * take the 'encoding' and 'errors' out of k
 * apply default 'encoding' and 'errors' from self.ek
 * validate dict to make sure 'errors' doesn't exist without an
   'encoding' or if encoding is None.
 * return a dict blank, with encoding, or with encoding and errors


##### applyEncoding(self, k):

Apply self.ek params to dict `k` as defaults. If self.errors is None,
that value will be excluded from the results. If self.encoding is 
None, neither encoding nor errors is included.

However, if an encoding is given, the encoding key in the specified
dict overrides the default (self.encoding); Further, if an encoding
exists (either as a default from this object or given as a key in the
given dict `k`) then errors value will also be included.

Returns the given `k`, updated with any alterations (as described 
above).

```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding='cp037')
eh.applyEncoding( dict(a=1, b=9, c=4) )
eh.applyEncoding( dict(a=1, b=9, c=4, encoding="utf_8") )

```
	
	
##### sansEncoding(self, k):

Return all keys from dict `k` except 'encoding' and 'errors'.

```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding='cp037')
eh.sansEncoding( dict(encoding="utf-8", a=1, b=9, c=4) )

```


##### validate(self, enc):

Check that `enc` matches either DEF_ENCODE, one of the ENCODINGS,
or something in the encodings.aliases.aliases dict.

The `strict` constructor arg has a strong effect on results. If
strict, the given `encoding` must *exactly* match a value from 
enchelp.ENCODINGS or encodings.aliases.aliases.

Result is always an item from ENCODINGS. If it matches an item from
encodings.aliases.aliases, it's translated to an item from ENCODINGS.
If no match can be found, ValueError is raised.

```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding='cp037')
eh.validate('cp037')
eh.validate('CP037')
eh.validate('cp_037')

```


##### match(self, encoding):

True if `encoding` matches self.encoding (or an alias).

```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding='cp037')

eh.match('cp037')
eh.match('CP037')
eh.match('cp_037')
eh.match('utf-8') # False!

```


##### encode(self, s):

Encode to bytes (if not already bytes). Returns bytes.

```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding='cp037')
cpbytes = eh.encode("abcdefg")
print (cpbytes)

```



##### decode(self, b):

Decode to unicode (if not already unicode). Returns unicode.

```python3
from trix.util.enchelp import *

cbpytes = b'\x81\x82\x83\x84\x85\x86\x87'

eh = EncodingHelper(encoding='cp037')
print ( eh.decode(cpbytes) )

```



##### mcode(self, mode, data):

Return `data` as bytes if `mode` contains "b", else encode data and
return unicode. In no case will an exception be raised due to `data`
already being encoded or decoded - it simply returns the data as
specified by `mode`.

```python3
from trix.util.enchelp import *
eh = EncodingHelper(encoding='cp037')

# returns data string as specified by `mode`
eh.mcode('r', "abcdefg")
eh.mcode('r', b'\x81\x82\x83\x84\x85\x86\x87')
eh.mcode('rb', "abcdefg")
eh.mcode('rb', b'\x81\x82\x83\x84\x85\x86\x87')

```
