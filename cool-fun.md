#
# Here's a list of fun things to try. I'll add to it as time passes.
# It's just things I want to remember how to do for fun... Very
# concise sets of lines that get information I need.
#


```python3

#
# UNICODE
#

#
# display all unicode data block names
#
from trix.data.udata import *
trix.display(udata.blocknames(), f='Table', width=2)

# maybe it'll fit with three columns...?
trix.display(sorted(udata.blocknames()), f='Table', width=3)


#
# use Cursor to get char count for each (alphabetically sorted) block
#
from trix.data.udata import *
from trix.data.cursor import *
c = Cursor(udata.blocks(), use=lambda p: p.set([p.i, p.v[1]-p.v[0]]))
trix.display(sorted([x.v for x in c.gen]), f='Table', width=2)

# ...or reversed to sort by count
c = Cursor(udata.blocks(), use=lambda p: p.set([p.v[1]-p.v[0], p.i]))
trix.display(sorted([x.v for x in c.gen]), f='Table', width=2)

# ... or show pretty in a Grid
c = Cursor(udata.blocks(), use=lambda p: p.set([p.i, p.v[1]-p.v[0]]))
trix.display(sorted([x.v for x in c.gen]), f='Grid', width=2)


#
# display charinfo properties
#
from trix.util.wrap import *
from trix.data.udata.charinfo import *
w = Wrap(charinfo("x").next())
p = w.i.properties
trix.display(sorted([x for x in p]), f='Table', width=5)


```
