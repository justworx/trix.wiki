
# How to use Scanner

The Scanner class reads text one character at a time, and parses it
based not only on the character itself, but on (potentially) every 
property of each individual character.

To use Scanner to it's fullest effect, you must understand how to use
the charinfo class. See [How to query udata](/how-to-query-udata) for
a mountain of information about the charinfo class.



###### scanning characters

The `charinfo` class provides the property `c`, which returns the 
current character. The `cc` returns the current character and advances
to the next character. The `char` property is an alias for `c.c`.

While a `Scanner.char` and `Scanner.c.c` are important pieces of 
information, they are only a tiny part of how Scanner works. The
`charinfo`, which is returned by `Scanner.c` and `Scanner.cc`, also
provide property values for the current character.

The full list of available property names is:

    'char', 'c', 'block', 'bidi', 'bidirectional', 'bracket', 'cat',
    'category', 'num', 'numeric', 'dec', 'decimal', 'dig', 'digit',
    'name', 'props', 'properties', 'bidiname', 'catname', 'ord'


Several of these are aliases (a space-saving measure for lambdas):

    bidi = bidirectional
    cat  = category
    char = c
    dec  = decimal
    dig  = digit
    num  = numeric


The great power of the Scanner class is in the on-demand availability 
of these properties for use in text-parsing callback methods.



###### callback selection

The root of the `Scanner` class functionality is in methods that rely
on callback functions to scan through characters. There are a variety
of convenience methods that make use of the methods described here.

The `ignore` method bypasses all characters that match the criteria
specified by a given callback executable. It stops on the character
following the last match.

The `collect` method collects all characters that match the criteria
specified by a given callback executable. It stops on the character
following the last match.


```python3

#
# test Scanner.collect / StopIteration
#

# import and create a scanner
from trix.x.scan import *
s = Scanner("Abc 123")

# show that the first character is 'A'
s.char

# show that collecting numeric characters returns '' and does not 
# advance the pointer (because the current character is not numeric).
s.collect(lambda ci: ci.numeric)
s.char

# show that collecting alpha characters does advance the pointer - it
# ends up on a ' ' space (the space directly after the previous alpha
# character).
s.collect(lambda ci: ci.alpha)
s.char

# move forward past the space and check the next character
s.cc
s.char

# now collect the numeric characters (starting on the 
# current character '1'...
s.collect(lambda ci: ci.numeric)

# check eof (it's True now)
s.eof

# show that since we've reached the end of data, calling
# self.char (or in fact any methond) raises an exception.
s.char


#
# Test Scanner.ignore / StopIteration
#

# import and create a scanner
from trix.x.scan import *
s = Scanner("Abc 123")

# show that ignore will move past specified characters and will
# leave the pointer on the next ' ' space.
s.ignore(lambda ci: ci.alpha)
s.char

# show that ignoring spaces leaves the pointer on the '1'
s.ignore(lambda ci: ci.space)
s.char

# show that ignoring all the characters to the end does NOT
# cause StopIteration...
s.ignore(lambda ci: ci.numeric)

# check eof (it's True now)
s.eof

# Requesting data after the last character does raise StopIteration.
s.char

```




###### complex methods

The `scanbidi` and `split` methods provide more complicated scans
that rely on the scanning callbacks (and some of their wrappers) but
don't fall under either category.

The `scanbidi` method must start on a character that is either a
quotation mark or a bidirectional character such as brackets or
braces - something that has a beginning and an end - otherwise it
will return None. The method ignores spaces and captures the entire
segment of text, ending at the closing bracket or quote. It accounts
for embedded brackets of the same character, only stopping when the
opening bracket is closed.

```
Scanner('["Test", {"hello": "world"}]').scanbidi()
```


The `split` method uses `scanbidi` to capture bracketed or quoted
sections of text so as to split text into the correct list, rather
than relying only on some character to delimit items.

```
Scanner('["Test", {"hello": "world"}]').split()
```






###### cover methods

Cover methods include:
 * passend()   # continue past lineends to the start of next line
 * passwhite() # pass all whitespace, stopping on next non-white char
 
 * scandigits  # collect all numeric digits (from any unicode block!)
 * scanid      # collect a series of identifier digits
 * scanto      # scan to the given character; stop on following char
 * scantoc     # scan to the next character that matches self.char




