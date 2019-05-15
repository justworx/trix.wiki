
# Querying Unicode Data

The `udata.query` feature can be of great help in understanding and
using the unicode database to its full potential. The `udata.query()`
classmethod accepts keyword arguments that let you specify the
information you need and the characters you need it from, and displays
results in an at least somewhat-tabular format.

 * Use the optional 'select' keyword argument to specify the properties to display for each selected character. If not specified, a small set of defaults is used that shows a general overview of each selected character
 * Use the 'blocks' keyword argument to pass a list (a python list object) of desired blocks to query. If not specified, all characters from all blocks are selected.
 * Use the 'where' keyword argument to specify an executable object (such as a function or lambda) that returns True only for characters you want to select. The executable object must accept one argument, a `udata.charinfo` object.

The query() classmethod will accept a "text" keyword in lieu of a set
of blocks. This exists so that you can examine a given string as if it
had been the result of a query.


#### Using `udata.query()`

Call the udata.query() method in the python interpreter, passing
keyword arguments as described above.

```python3
from trix.data.udata import *
udata.query(
  blocks=['Basic Latin', "Gothic"], 
  where=lambda ci: ci.num != None
)

```

The example above selects characters with a numeric value from the 
"Basic Latin" and "Gothic" blocks.

    >>> from trix.data.udata import *
    >>> udata.query(
    ...   blocks=['Basic Latin', "Gothic"], 
    ...   where=lambda ci: ci.num != None
    ... )

    BLOCK        ORD      CHAR  BIDI  BRACKET  CAT  NUM    NAME
    Basic Latin  0x30     '0'   EN    None     Nd   0.0    DIGIT ZERO
    Basic Latin  0x31     '1'   EN    None     Nd   1.0    DIGIT ONE
    Basic Latin  0x32     '2'   EN    None     Nd   2.0    DIGIT TWO
    Basic Latin  0x33     '3'   EN    None     Nd   3.0    DIGIT THREE
    Basic Latin  0x34     '4'   EN    None     Nd   4.0    DIGIT FOUR
    Basic Latin  0x35     '5'   EN    None     Nd   5.0    DIGIT FIVE
    Basic Latin  0x36     '6'   EN    None     Nd   6.0    DIGIT SIX
    Basic Latin  0x37     '7'   EN    None     Nd   7.0    DIGIT SEVEN
    Basic Latin  0x38     '8'   EN    None     Nd   8.0    DIGIT EIGHT
    Basic Latin  0x39     '9'   EN    None     Nd   9.0    DIGIT NINE
    Gothic       0x10341  '𐍁'   L     None     Nl   90.0   GOTHIC LETTER NINETY
    Gothic       0x1034A  '𐍊'   L     None     Nl   900.0  GOTHIC LETTER NINE HUNDRED
    qtime: 0.176986


Notice that the first line of the printed results presents column
titles in all capital letters (to make distinction easier). This is
the default set of result titles, used because no "select" keyword
argument was given to the `udata.query()` method.

The full list of available column titles is:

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
    props = properties



###### Using the "text" keyword argument

Pass a string using the 'text` keyword argument if you want info
in individual unicode characters.

```python3
from trix.data.udata import *
udata.query(text="Test!", select="ord char bidi bidiname cat catname")

```

    ORD   CHAR  BIDI  BIDINAME       CAT  CATNAME
    0x54  'T'   L     Left_To_Right  Lu   Uppercase_Letter
    0x65  'e'   L     Left_To_Right  Ll   Lowercase_Letter
    0x73  's'   L     Left_To_Right  Ll   Lowercase_Letter
    0x74  't'   L     Left_To_Right  Ll   Lowercase_Letter
    0x21  '!'   ON    Other_Neutral  Po   Other_Punctuation
    qtime: 0.000691

Notice that the column titles are different because this particular
set of columns was requested (in this order) by the "select" keyword
argument.


More query examples will be given in the
[Query Examples](https://github.com/justworx/trix/wiki/how-to-query-udata#query-examples)
section below, but first, an explaination of the `charinfo` class is 
in order.


### charinfo

The `udata.charinfo` class is a text iterator that provides extended
information for current unicode character. It's used internally by the
`data.scan` and `udata.query()` objects.

A `charinfo` object can be created by passing text, an iterator, or
a generator to the `charinfo()` constructor, but the common use for
charinfo objects is as the argument to callback methods.

The `udata.query` keyword argument "where" expects a callback method
or lambda that receives a charinfo object. The method should then use
the charinfo object to determine whether the current character is to
be selected for the final results. In such cases, you must use the
charinfo object's properties to determine whether to select.

    udata.query(where=lambda ci: ci.PROPERTY = SELECTION_CRITERION ...)

The udata.query method calls the "where" lambda once for each
character in the query. Only those characters for which the callback
lambda (or function, or method) returns True will be selected and
displayed.


```python3
from trix.data.udata import *
udata.query(where=lambda ci: ci.cat=='Pc')

```

#### `charinfo()` properties

Because `charinfo` is an iterator, a large number of informational
properties can be supported with very low memory overhead.

The full list of charinfo properties is:

			alpha             alphanum       bidi       bidiname
			bidirectional     block          br         bracket 
			brname            cat            category   catname 
			combining         comma          connector  dec     
			decimal           decomposition  dig        digit   
			east_asian_width  lend           linebreak  lineend 
			mirrored          name           num        numeric 
			ord               properties     props      quote   
			sep               space          ss         sub     
			sup               tab            white              




###### From python's `unicodedata` module

    name            : Return unicodedata.name.
    decimal         : Return unicodedata.decimal.
    digit           : Return unicodedata.digit.
    numeric         : Return unicodedata.numeric.
    category        : Return unicodedata.category.
    bidirectional   : Return unicodedata.bidirectional.
    combining       : Return unicodedata.combining.
    east_asian_width: Return unicodedata.east_asian_width.
    mirrored        : Return unicodedata.mirrored.
    decomposition   : Return unicodedata.decomposition.


###### From the trix `data.udata` package

    block     : Return the name of the block containing this character.
    bracket   : Return bracket data. 
    properties: Return properties associated with this character.
    ord       : Ordinal string.


###### Aliases

Aliases are intended for use in scanquery and in lambdas where space
is tight. The set includes:

    bidi : Alias for unicodedata.bidirectional.
    cat  : Alias for unicodedata.category.
    num  : Alias for unicodedata.numeric.
    dec  : Alias for unicodedata.decimal.
    dig  : Alias for unicodedata.digit.
    props: Alias for udata.properties.
    lend : Alias for self.lineend.


###### Used Internally

Properties in this section are not selectable in udata.query,
but exist for use by trix classes (Eg., Scanner) and certainly
may be useful in query "where" lambdas.

    quote    : True if character has the property 'Quotation_Mark'
    space    : True if the current character is 'White_Space'.
    white    : True if BIDI is "S", "WS", or "B"; Eg., space, tab,
               lineend (CR or LF).
    ss       : -1 if subscript; 1 if superscript; zero if neither;
    sub      : True if subscript.
    sup      : True if superscript.
    alpha    : True for letters.
    alphanum : True for digits and letters.
    connector: True for 'underscore' (LOW LINE, TIE) connectors.
    lineend  : True if line-ending character (CR, LF, 0x85).


###### Display Features

These are not intended for use in program code, but they can be useful
for informational purposes. Use them to lookup the meaning of bidi
codes, category codes, etc...

    bidiname: Full name expanded from `self.bidirectional` code.
    catname : Full name expanded from `self.category` code.
    info    : Return a dict with all attributes of the current character.


#### Query Examples

Here are some example queries to show various ways of using the
udata.query() classmethod.


**Select Arabic Digits**
```python3
from trix.data.udata import *
udata.query(select="ord char dec name",
   blocks=[
     "Arabic", 'Arabic Supplement', 'Arabic Extended-A',
     'Arabic Presentation Forms-A', 'Arabic Presentation Forms-B',
     'Old South Arabian', 'Old North Arabian'
   ],
   where=lambda ci: ci.dec != None
)

```

    ORD    CHAR  DEC  NAME
    0x660  '٠'   0    ARABIC-INDIC DIGIT ZERO
    0x661  '١'   1    ARABIC-INDIC DIGIT ONE
    0x662  '٢'   2    ARABIC-INDIC DIGIT TWO
    0x663  '٣'   3    ARABIC-INDIC DIGIT THREE
    0x664  '٤'   4    ARABIC-INDIC DIGIT FOUR
    0x665  '٥'   5    ARABIC-INDIC DIGIT FIVE
    0x666  '٦'   6    ARABIC-INDIC DIGIT SIX
    0x667  '٧'   7    ARABIC-INDIC DIGIT SEVEN
    0x668  '٨'   8    ARABIC-INDIC DIGIT EIGHT
    0x669  '٩'   9    ARABIC-INDIC DIGIT NINE
    0x6F0  '۰'   0    EXTENDED ARABIC-INDIC DIGIT ZERO
    0x6F1  '۱'   1    EXTENDED ARABIC-INDIC DIGIT ONE
    0x6F2  '۲'   2    EXTENDED ARABIC-INDIC DIGIT TWO
    0x6F3  '۳'   3    EXTENDED ARABIC-INDIC DIGIT THREE
    0x6F4  '۴'   4    EXTENDED ARABIC-INDIC DIGIT FOUR
    0x6F5  '۵'   5    EXTENDED ARABIC-INDIC DIGIT FIVE
    0x6F6  '۶'   6    EXTENDED ARABIC-INDIC DIGIT SIX
    0x6F7  '۷'   7    EXTENDED ARABIC-INDIC DIGIT SEVEN
    0x6F8  '۸'   8    EXTENDED ARABIC-INDIC DIGIT EIGHT
    0x6F9  '۹'   9    EXTENDED ARABIC-INDIC DIGIT NINE
    qtime: 0.042960
    >>>


**Select Fraction Characters**
```python3
from trix.data.udata import *
udata.query(
  select="ord char num dig dec name",
  where=lambda ci: ci.num and (ci.num != int(ci.num))
)

```

    ORD    CHAR  NUM    DIG   DEC   NAME
    0xBC   '¼'   0.25   None  None  VULGAR FRACTION ONE QUARTER
    0xBD   '½'   0.5    None  None  VULGAR FRACTION ONE HALF
    0xBE   '¾'   0.75   None  None  VULGAR FRACTION THREE QUARTERS
    0x9F4  '৴'   0.0625 None  None  BENGALI CURRENCY NUMERATOR ONE
    0x9F5  '৵'   0.125  None  None  BENGALI CURRENCY NUMERATOR TWO
    0x9F6  '৶'   0.1875 None  None  BENGALI CURRENCY NUMERATOR THREE
    0x9F7  '৷'    0.25   None  None  BENGALI CURRENCY NUMERATOR FOUR
    0x9F8  '৸'   0.75   None  None  BENGALI CURRENCY NUMERATOR ONE LESS THAN THE DENOMINATOR
    0xB72  '୲'    0.25   None  None  ORIYA FRACTION ONE QUARTER
    0xB73  '୳'   0.5     None  None  ORIYA FRACTION ONE HALF

...The list goes on, but I'll cut it off here.


    This is a good place to note that some queries will yield results
    that, though close enough to understand, are not quite perfectly
    "lined up" due to the variable widths of some characters.



#### How to formulate a "where" clause

Finding the characters you need can turn out to be more art than
science. Here are some examples that may shed some light on how to
narrow a search to perfection.

First, start with a character that is *like* the set of characters you
want to locate. For these examples, we'll look for characters like the
underscore ("_").


###### Finding Underscores

We'll start with an easy one. Underscore characters, it turns out, are
pretty easy to identify. Start by querying some text:


**Finding Underscores**
```python3
from trix.data.udata import *
udata.query(
  text="_",
  select="ord char bidi bidiname cat catname properties"
)

```

    ORD   CHAR  BIDI  BIDINAME       CAT  CATNAME                PROPERTIES
    0x5F  '_'   ON    Other_Neutral  Pc   Connector_Punctuation
    qtime: 0.000340


The "bidi", "cat", and "properties" values can now be used in a true
query (with a "where" clause) to find characters that match.


```python3
from trix.data.udata import *
udata.query(
  select="ord char bidi bidiname cat catname properties",
  where=lambda ci: ci.bidi=='ON' and ci.cat=='Pc'
)

```

    ORD     CHAR  BIDI  BIDINAME       CAT  CATNAME                PROPERTIES
    0x5F    '_'   ON    Other_Neutral  Pc   Connector_Punctuation
    0x203F  '‿'   ON    Other_Neutral  Pc   Connector_Punctuation
    0x2040  '⁀'   ON    Other_Neutral  Pc   Connector_Punctuation  Other_Math
    0x2054  '⁔'   ON    Other_Neutral  Pc   Connector_Punctuation
    0xFE33  '︳'   ON    Other_Neutral  Pc   Connector_Punctuation
    0xFE34  '︴'   ON    Other_Neutral  Pc   Connector_Punctuation
    0xFE4D  '﹍'   ON    Other_Neutral  Pc   Connector_Punctuation
    0xFE4E  '﹎'   ON    Other_Neutral  Pc   Connector_Punctuation
    0xFE4F  '﹏'   ON    Other_Neutral  Pc   Connector_Punctuation
    0xFF3F  '＿'   ON    Other_Neutral  Pc   Connector_Punctuation
    qtime: 0.418472


It's easy to see that the selected list are valid underscores when
running python3. Create a variable name from a combination of all the
result characters and assign it a value.

```python3
_‿⁀︴﹍﹎﹏＿ = 9
_‿⁀︴﹍﹎﹏＿

````

    >>> _‿⁀︴﹍﹎﹏＿ = 9
    >>> _‿⁀︴﹍﹎﹏＿
    9


    NOTE: For the record: I doubt this would work in python 2. It's
          not something I'd actually recommend doing in either; it's 
          only here to show that these characters are all valid for 
          identifiers.



#### More Difficult Character Conquests

Matching underscores, as shown above, is easy compared to matching
commas. The comma shares bidi, cat, and property names with many other
characters, so a bit more effort must go into finding characters that
are actual commas (as opposed to modifiers, or characters with a comma
somehow attached).


**Finding Commas**
```python3
from trix.data.udata import *
udata.query(text=",", select="ord char bidi cat properties" )

```

    ORD   CHAR  BIDI  CAT  PROPERTIES
    0x2C  ','   CS    Po   Pattern_Syntax Terminal_Punctuation
    qtime: 0.000246


Based on that result, try a query checking bidi and cat matches...

**Finding commas based on cat and bidi properties**
```python3
from trix.data.udata import *
udata.query(
  select="ord char bidi cat props",
  where=lambda ci: ci.bidi=='CS' and ci.cat=='Po'
)

```

    ORD     CHAR  BIDI  CAT  PROPS
    0x2C    ','   CS    Po   Pattern_Syntax Terminal_Punctuation
    0x2E    '.'   CS    Po   Pattern_Syntax Sentence_Terminal Terminal_Punctuation
    0x2F    '/'   CS    Po   Pattern_Syntax
    0x3A    ':'   CS    Po   Pattern_Syntax Terminal_Punctuation
    0x60C   '،'   CS    Po   Terminal_Punctuation
    0xFE50  '﹐'   CS    Po   Terminal_Punctuation
    0xFE52  '﹒'   CS    Po   Sentence_Terminal Terminal_Punctuation
    0xFE55  '﹕'   CS    Po   Terminal_Punctuation
    0xFF0C  '，'   CS    Po   Terminal_Punctuation
    0xFF0E  '．'   CS    Po   Sentence_Terminal Terminal_Punctuation
    0xFF0F  '／'   CS    Po
    0xFF1A  '：'   CS    Po   Terminal_Punctuation
    qtime: 0.405893

Clearly, the bidi (bidirectional) and cat (category) properties do not
serve to indicate characters that operate as a comma would be expected
to do. Fortunately, there's another indicator that may narrow the
search in some ways while expanding it in others.



###### A Solution

Finding a solution may take several steps, but don't give up!

```python3
from trix.data.udata import *
udata.query(
  select="ord char bidi bidiname cat catname name",
  where=lambda ci: "COMMA" in ci.name
)

```

This result gets us a step closer, but still contains a lot of results
that aren't really "a comma".


    ORD      CHAR  BIDI  BIDINAME          CAT  CATNAME            NAME
    0x2C     ','   CS    Common_Separator  Po   Other_Punctuation  COMMA
    0x218    'Ș'   L     Left_To_Right     Lu   Uppercase_Letter   LATIN CAPITAL LETTER S WITH COMMA BELOW
    0x219    'ș'   L     Left_To_Right     Ll   Lowercase_Letter   LATIN SMALL LETTER S WITH COMMA BELOW
    0x21A    'Ț'   L     Left_To_Right     Lu   Uppercase_Letter   LATIN CAPITAL LETTER T WITH COMMA BELOW
    0x21B    'ț'   L     Left_To_Right     Ll   Lowercase_Letter   LATIN SMALL LETTER T WITH COMMA BELOW
    0x2BB    'ʻ'   L     Left_To_Right     Lm   Modifier_Letter    MODIFIER LETTER TURNED COMMA
    0x2BD    'ʽ'   L     Left_To_Right     Lm   Modifier_Letter    MODIFIER LETTER REVERSED COMMA
    0x312    '̒'    NSM   None              Mn   Nonspacing_Mark    COMBINING TURNED COMMA ABOVE
    0x313    '̓'    NSM   None              Mn   Nonspacing_Mark    COMBINING COMMA ABOVE
    0x314    '̔'    NSM   None              Mn   Nonspacing_Mark    COMBINING REVERSED COMMA ABOVE
    0x315    '̕'    NSM   None              Mn   Nonspacing_Mark    COMBINING COMMA ABOVE RIGHT
    0x326    '̦'    NSM   None              Mn   Nonspacing_Mark    COMBINING COMMA BELOW
    0x55D    '՝'   L     Left_To_Right     Po   Other_Punctuation  ARMENIAN COMMA
    0x60C    '،'   CS    Common_Separator  Po   Other_Punctuation  ARABIC COMMA
    0x7F8    '߸'   ON    Other_Neutral     Po   Other_Punctuation  NKO COMMA
    0x1363   '፣'   L     Left_To_Right     Po   Other_Punctuation  ETHIOPIC COMMA
    0x1802   '᠂'   ON    Other_Neutral     Po   Other_Punctuation  MONGOLIAN COMMA
    0x1808   '᠈'   ON    Other_Neutral     Po   Other_Punctuation  MONGOLIAN MANCHU COMMA
    0x236A   '⍪'   L     Left_To_Right     So   Other_Symbol       APL FUNCTIONAL SYMBOL COMMA BAR
    0x275B   '❛'   ON    Other_Neutral     So   Other_Symbol       HEAVY SINGLE TURNED COMMA QUOTATION MARK ORNAMENT
    0x275C   '❜'   ON    Other_Neutral     So   Other_Symbol       HEAVY SINGLE COMMA QUOTATION MARK ORNAMENT
    0x275D   '❝'   ON    Other_Neutral     So   Other_Symbol       HEAVY DOUBLE TURNED COMMA QUOTATION MARK ORNAMENT
    0x275E   '❞'   ON    Other_Neutral     So   Other_Symbol       HEAVY DOUBLE COMMA QUOTATION MARK ORNAMENT
    0x275F   '❟'    ON    Other_Neutral     So   Other_Symbol       HEAVY LOW SINGLE COMMA QUOTATION MARK ORNAMENT
    0x2760   '❠'   ON    Other_Neutral     So   Other_Symbol       HEAVY LOW DOUBLE COMMA QUOTATION MARK ORNAMENT
    0x2A29   '⨩'   ON    Other_Neutral     Sm   Math_Symbol        MINUS SIGN WITH COMMA ABOVE
    0x2E32   '⸲'    ON    Other_Neutral     Po   Other_Punctuation  TURNED COMMA
    0x2E34   '⸴'    ON    Other_Neutral     Po   Other_Punctuation  RAISED COMMA
    0x2E41   '⹁'    ON    Other_Neutral     Po   Other_Punctuation  REVERSED COMMA
    0x3001   '、'   ON    Other_Neutral     Po   Other_Punctuation  IDEOGRAPHIC COMMA
    0xA4FE   '꓾'    L     Left_To_Right     Po   Other_Punctuation  LISU PUNCTUATION COMMA
    0xA60D   '꘍'    ON    Other_Neutral     Po   Other_Punctuation  VAI COMMA
    0xA6F5   '꛵'    L     Left_To_Right     Po   Other_Punctuation  BAMUM COMMA
    0xA72E   'Ꜯ'    L     Left_To_Right     Lu   Uppercase_Letter   LATIN CAPITAL LETTER CUATRILLO WITH COMMA
    0xA72F   'ꜯ'    L     Left_To_Right     Ll   Lowercase_Letter   LATIN SMALL LETTER CUATRILLO WITH COMMA
    0xFE10   '︐'   ON    Other_Neutral     Po   Other_Punctuation  PRESENTATION FORM FOR VERTICAL COMMA
    0xFE11   '︑'   ON    Other_Neutral     Po   Other_Punctuation  PRESENTATION FORM FOR VERTICAL IDEOGRAPHIC COMMA
    0xFE50   '﹐'    CS    Common_Separator  Po   Other_Punctuation  SMALL COMMA
    0xFE51   '﹑'   ON    Other_Neutral     Po   Other_Punctuation  SMALL IDEOGRAPHIC COMMA
    0xFF0C   '，'   CS    Common_Separator  Po   Other_Punctuation  FULLWIDTH COMMA
    0xFF64   '､'    ON    Other_Neutral     Po   Other_Punctuation  HALFWIDTH IDEOGRAPHIC COMMA
    0x1DA87  '𝪇'   L     Left_To_Right     Po   Other_Punctuation  SIGNWRITING COMMA
    0x1F101  '🄁'   EN    European_Number   No   Other_Number       DIGIT ZERO COMMA
    0x1F102  '🄂'   EN    European_Number   No   Other_Number       DIGIT ONE COMMA
    0x1F103  '🄃'   EN    European_Number   No   Other_Number       DIGIT TWO COMMA
    0x1F104  '🄄'   EN    European_Number   No   Other_Number       DIGIT THREE COMMA
    0x1F105  '🄅'   EN    European_Number   No   Other_Number       DIGIT FOUR COMMA
    0x1F106  '🄆'   EN    European_Number   No   Other_Number       DIGIT FIVE COMMA
    0x1F107  '🄇'   EN    European_Number   No   Other_Number       DIGIT SIX COMMA
    0x1F108  '🄈'   EN    European_Number   No   Other_Number       DIGIT SEVEN COMMA
    0x1F109  '🄉'   EN    European_Number   No   Other_Number       DIGIT EIGHT COMMA
    0x1F10A  '🄊'   EN    European_Number   No   Other_Number       DIGIT NINE COMMA
    0x1F676  '🙶'  ON    Other_Neutral     So   Other_Symbol       SANS-SERIF HEAVY DOUBLE TURNED COMMA QUOTATION MARK ORNAMENT
    0x1F677  '🙷'  ON    Other_Neutral     So   Other_Symbol       SANS-SERIF HEAVY DOUBLE COMMA QUOTATION MARK ORNAMENT
    0x1F678  '🙸'  ON    Other_Neutral     So   Other_Symbol       SANS-SERIF HEAVY LOW DOUBLE COMMA QUOTATION MARK ORNAMENT
    qtime: 0.503722


Again, the results indicate a lot more "comma" than just your typical
comma. However, closer inspection reveals that characters in the
category "Po" seem to be "just plain commas", so one more alteration
to the where clause might give us just what we need:


```python3
from trix.data.udata import *
udata.query(
  select="ord char bidi bidiname cat catname name",
  where=lambda ci: (ci.cat == 'Po') and ("COMMA" in ci.name)
)

```

Finally, results indicate the set of real comma characters and exclude
characters mixed with commas. 


    ORD      CHAR  BIDI  BIDINAME          CAT  CATNAME            NAME
    0x2C     ','   CS    Common_Separator  Po   Other_Punctuation  COMMA
    0x55D    '՝'   L     Left_To_Right     Po   Other_Punctuation  ARMENIAN COMMA
    0x60C    '،'   CS    Common_Separator  Po   Other_Punctuation  ARABIC COMMA
    0x7F8    '߸'   ON    Other_Neutral     Po   Other_Punctuation  NKO COMMA
    0x1363   '፣'   L     Left_To_Right     Po   Other_Punctuation  ETHIOPIC COMMA
    0x1802   '᠂'   ON    Other_Neutral     Po   Other_Punctuation  MONGOLIAN COMMA
    0x1808   '᠈'   ON    Other_Neutral     Po   Other_Punctuation  MONGOLIAN MANCHU COMMA
    0x2E32   '⸲'   ON    Other_Neutral     Po   Other_Punctuation  TURNED COMMA
    0x2E34   '⸴'   ON    Other_Neutral     Po   Other_Punctuation  RAISED COMMA
    0x2E41   '⹁'   ON    Other_Neutral     Po   Other_Punctuation  REVERSED COMMA
    0x3001   '、'  ON    Other_Neutral     Po   Other_Punctuation  IDEOGRAPHIC COMMA
    0xA4FE   '꓾'   L     Left_To_Right     Po   Other_Punctuation  LISU PUNCTUATION COMMA
    0xA60D   '꘍'   ON    Other_Neutral     Po   Other_Punctuation  VAI COMMA
    0xA6F5   '꛵'   L     Left_To_Right     Po   Other_Punctuation  BAMUM COMMA
    0xFE10   '︐'  ON    Other_Neutral     Po   Other_Punctuation  PRESENTATION FORM FOR VERTICAL COMMA
    0xFE11   '︑'  ON    Other_Neutral     Po   Other_Punctuation  PRESENTATION FORM FOR VERTICAL IDEOGRAPHIC COMMA
    0xFE50   '﹐'   CS    Common_Separator  Po   Other_Punctuation  SMALL COMMA
    0xFE51   '﹑'  ON    Other_Neutral     Po   Other_Punctuation  SMALL IDEOGRAPHIC COMMA
    0xFF0C   '，'  CS    Common_Separator  Po   Other_Punctuation  FULLWIDTH COMMA
    0xFF64   '､'   ON    Other_Neutral     Po   Other_Punctuation  HALFWIDTH IDEOGRAPHIC COMMA
    0x1DA87  '𝪇'  L     Left_To_Right    Po   Other_Punctuation  SIGNWRITING COMMA
    qtime: 0.421459


So the final result seems to be: Select characters with "COMMA" in the
name and a category code of "Po".



#### More Example Queries

Here are a few more query examples.

**Looking up properties**
Looking up "properties" is relatively slow, so it should be the 
last specified if there are more than one selection criteria in a 
'where' callable. For example, if you're looking for characters 
with the "White_Space" property, you might check for a bidi value 
of "WS" before checking that "White_Space" is in the properties 
list.

```python3

from trix.data.udata import *
udata.query(
	select='ord char bidi bidiname cat catname props',
	where=lambda ci: ci.bidi=='WS' and 'White_Space' in ci.props
)

```


**Looking for specific characters***
If you have a specific set of characters you want to learn more about,
use the 'text' keyword instead of 'blocks'.

```python3
from trix.data.udata import *
udata.query(
  text="/\\|", 
  select="char bidi bidiname cat catname name props"
)
```

** Narrowing searches**
This one looks for pattern syntax with bidi and cat like "/". Because
neither blocks nor text is specified, it searches all characters.

```python3
from trix.data.udata import *
udata.query(
  select="block char bidi cat name props",
  where=lambda c: (c.bidi=='CS') and (c.cat=='Po')
)

```

**Look for every "SOLIDUS"**
Using the "name' property is often the right way to find what you're
looking for.

```python3
from trix.data.udata import *
udata.query(
  select="block ord char name props",
  where=lambda c: "SOLIDUS" in c.name
)

```



#### Retrieving Query Result Objects

Hopefully now the mechanism for generating the query results you need
is clear, but you may want to retrieve this information as a list of
lists rather than simply displaying it immediately in the terminal.

Here's how:

1. Create a ScanQuery object passing any required "text" and/or 
   "blocks" specifiers as keyword arguments.
2. Call the ScanQuery object's `query()` method passing any required
   "select" and/or "where" keyword arguments.

A list will be returned containing one list for each result.

```python3
from trix.data.udata.query import ScanQuery
q = ScanQuery(text="1a2b3")
r = q.query(where=lambda ci: ci.cat == 'Nd')
print (r[0])

```
