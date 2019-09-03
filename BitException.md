The BitException class represents a generic exception thrown from the bit7z classes. 

```cpp
#include "bitexception.hpp"
```

_inherits from **runtime_error**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitException](#bitexception-const-char-message-hresult-codee_fail-)( const char *message, HRESULT code=E_FAIL ) |
|  | [BitException](#bitexception-const-char-message-dword-code-)( const char *message, DWORD code ) |
|  | [BitException](#bitexception-const-wstring-message-hresult-codee_fail-)( const wstring &message, HRESULT code=E_FAIL ) |
|  | [BitException](#bitexception-const-wstring-message-dword-code-)( const wstring &message, DWORD code ) |
| HRESULT | [getErrorCode](#hresult-geterrorcode)() |


## Member Function Documentation

#### BitException( const char *message, HRESULT code=E_FAIL )
Constructs a BitException object with the given message.

<br/>

#### BitException( const char *message, DWORD code )
Constructs a BitException object with the given message.

**Note:** The Win32 error code is converted to a HRESULT code through HRESULT_FROM_WIN32 macro.

<br/>

#### BitException( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &message, HRESULT code=E_FAIL )
Constructs a BitException object with the given message.

**Note:** The wstring argument is converted into a string and then passed to the base class constructor.

<br/>

#### BitException( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &message, DWORD code )
Constructs a BitException object with the given message.

**Note:** The wstring argument is converted into a string and then passed to the base class constructor.

<br/>

#### HRESULT getErrorCode()
Returns the HRESULT code associated with the exception object. 

<br/>

