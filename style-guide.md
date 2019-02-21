
# The `trix` Documentation Style Guide

It's important to write documentation using markdown that strictly
adheres to the `trix` wiki style guide. Doing so will help insure the
wiki markdown can be machine-processed for conversion to other formats
and for extended "help" features.

The remainder of this document describes the proper use of the number
of '#' characters to use for various types of heading - particularly,
the kind of content that belongs in various various types of section.



# Package or Informational Page Description

Use one hash character to denote the subject as being either:
 * A wiki page description, or...
 * The full pythonic path to the package being documented.



## Module

The full pythonic path to the module being documented, starting
from within the trix package. 
Eg., trix.data.scan



### Class

The full pythonic path to the class being documented.
Eg., trix.data.scan.Scanner 



#### Descriptive Section

Any descriptive text.



##### Function or Method

The full pythonic path to the function or method being documented.
Eg., trix.data.scan.Scanner.split



###### Descriptive Subsection

Any descriptive text. Subsection content should typically be related   
to the content of the previous package, module, class, or descriptive 
content section of prefixed by a smaller number of pound-signs (#).




