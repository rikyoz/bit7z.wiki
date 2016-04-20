# BitException class

The BitException class represents a generic exception thrown from the bit7z classes. 

~~~~{.cpp}
#include "bitexception.hpp"
~~~~

**inherits from runtime_error**

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitException](#bitexception-const-string-message-)( const string &message ) |
|  | [BitException](#bitexception-const-wstring-message-)( const wstring &message ) |

## Member Function Documentation

#### [BitException](./BitException-Class)( const <a href="http://www.cplusplus.com/reference/string/string/" target="_blank">string</a> &message )
Constructs a BitException object with the given message.

<br/>
#### [BitException](./BitException-Class)( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &message )
Constructs a BitException object with the given message.

**Note:** the wstring argument is converted into a string and then passed to the base class constructor

<br/>
