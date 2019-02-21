
# Trix Basics

This is documentation for trix version 0, rough draft four.

This documentation is under construction and is certainly incomplete.
Some portions may be out-of-date at any given time due to constant 
development.



## About Trix

The `trix` package is a python programming library. It has been 
tested in python versions 2.7.12 and 3.5.2 on a Linux operating
system.

The package is released under the GNU Affero General Public License. 
Please be sure you understand the license agreement before using this
software. You should have received a copy of the GNU Affero General 
Public License along with the `trix` python package or software that 
includes it. If not, see: <https://www.gnu.org/licenses/>.
    
    The `trix` package is still in the "rough draft" stage. There
    may be many undiscovered bugs. There's no code in the package
    that is beyond the possibility of change.
    
That said, there are currently many useful features that should be
at least somewhat stable, so this documentation is released in the
hope that it may be of some use immediately.



## Package Contents

The `trix` package is organized into six subpackages:

**[trix](https://github.com/justworx/trix/wiki/trix)**
The `trix` module contains or wraps the most basic features of the 
trix package. Most modules within the trix package (excluding modules
that define the very most basic features) import * from trix.

**[trix.app](https://github.com/justworx/trix/wiki/trix.app)**
The `trix.app` subpackage is new. It contains a plugin system for
handling commands given on the command line. There's much more planned
for `trix.app`, but that must come later.

**[trix.data](https://github.com/justworx/trix/wiki/trix.data)**
The `trix.data` subpackage contains modules and packages related to
storing, parsing, and otherwise using data.

**[trix.fmt](https://github.com/justworx/trix/wiki/trix.fmt)**
The `trix.fmt` subpackage is all about formatting data as text. It 
features JSON and Grid-like display formats for humans, as well as
some machine-readable formating for portability.

**[trix.fs](https://github.com/justworx/trix/wiki/trix.fs)**
The `trix.fs` subpackage implements features related to the file
system - in particular, it provides a standardized method of reading 
and writing of text with a variety of file types.

**[trix.net](https://github.com/justworx/trix/wiki/trix.net)**
The `trix.net` subpackage is mainly geared toward socket connections,
and implements `Connect`, `Server`, and a variety of server `Handler`
classes, as well as a simple "trix-style" interface to `url.open`.

**[trix.util](https://github.com/justworx/trix/wiki/trix.util)**
The `trix.util` subpackage is packed with a variety of unrelated
features that don't exactly fall into any of the above categories.



## "How To" Tutorials

 * [How to query the unicode database](https://github.com/justworx/trix/wiki/how-to-query-udata)
 * [How to use streams](https://github.com/justworx/trix/wiki/how-to-use-streams)
 * [How to use a buffer](https://github.com/justworx/trix/wiki/how-to-use-buffer)
 * [How to use a cursor](https://github.com/justworx/trix/wiki/how-to-use-cursor)
 * [How to use a database](https://github.com/justworx/trix/wiki/how-to-use-database)

[More How-To Docs](https://github.com/justworx/trix/wiki/how-to)



## Documentation Style Guide

It's important to write documentation using markdown that strictly
adheres to the `trix` wiki style guide. Doing so will help insure the
wiki markdown can be machine-processed for conversion to other formats
and for extended "help" features.

[Read more about trix documentation style](https://github.com/justworx/trix/wiki/style-guide)


