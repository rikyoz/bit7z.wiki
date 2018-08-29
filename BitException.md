The BitException class represents a generic exception thrown from the bit7z classes. 

```cpp
#include "bitexception.hpp"
```

_inherits from **runtime_error**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitException](#bitexception-const-string-message-)( const string &message ) |
|  | [BitException](#bitexception-const-wstring-message-)( const wstring &message ) |


## Member Function Documentation

#### BitException( const [string](http://www.cplusplus.com/reference/string/string/) &message )
Constructs a BitException object with the given message.

<br/>

#### BitException( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &message )
Constructs a BitException object with the given message.

**Note:** The wstring argument is converted into a string and then passed to the base class constructor.

<br/>

