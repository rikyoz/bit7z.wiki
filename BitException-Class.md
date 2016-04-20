# BitException class

The BitException class represents a generic exception thrown from the bit7z classes. 

~~~~{.cpp}
#include "bitexception.hpp"
~~~~

**inherits from [**runtime_error**](http://www.cplusplus.com/reference/stdexcept/runtime_error/)**

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitException](#bitexceptionconst-string-message)( const string &message ) |
|  | [BitException](#bitexceptionconst-wstring-message)( const wstring &message ) |

## Member Function Documentation

#### [BitException]( /BitException-Class )( const [**string**]( http://www.cplusplus.com/reference/string/string/ ) &message )
Constructs a BitException object with the given message.

<br/>
#### [BitException]( /BitException-Class )( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &message )
Constructs a BitException object with the given message.

**Note:** the wstring argument is converted into a string and then passed to the base class constructor

<br/>
