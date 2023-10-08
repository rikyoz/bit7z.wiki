The [BitException](./BitException) class represents a generic exception thrown from the bit7z classes.

```cpp
#include <bit7z/bitexception.hpp>
```

_inherits from **system_error**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitException](#bitexception-const-char-message-stderror_code-code-const-tstring-file-)( const char* message, std::error_code code, const tstring& file ) |
|  | [BitException](#bitexception-const-char-message-stderror_code-code-failedfiles-files---)( const char* message, std::error_code code, FailedFiles&& files = {} ) |
|  | [BitException](#bitexception-const-char-message-stderror_code-code-tstring-file-)( const char* message, std::error_code code, tstring&& file ) |
|  | [BitException](#bitexception-const-stdstring-message-stderror_code-code-)( const std::string& message, std::error_code code ) |
| const FailedFiles & | [failedFiles](#auto-failedfiles-const-noexcept---const-failedfiles)() const noexcept |
| HRESULT | [hresultCode](#auto-hresultcode-const-noexcept---hresult)() const noexcept |
| native_code_type | [nativeCode](#auto-nativecode-const-noexcept---native_code_type)() const noexcept |
| int | [posixCode](#auto-posixcode-const-noexcept---int)() const noexcept |

## Member Function Documentation

### BitException( const char* message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code, const [tstring](./bit7z#typedef-tstring)& file )

Constructs a BitException object with the given message, and the specific file that failed.

_Parameters_:

- **message**: the message associated with the exception object.
- **code**: the HRESULT code associated with the exception object.
- **file**: the file that failed during the operation.<br/>

### BitException( const char* message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code, [FailedFiles](./bit7z#typedef-FailedFiles)&& files = {} )

Constructs a BitException object with the given message, and the specific files that failed.

_Parameters_:

- **message**: the message associated with the exception object.
- **files**: the vector of files that failed, with the corresponding error codes.
- **code**: the HRESULT code associated with the exception object.<br/>

### BitException( const char* message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code, [tstring](./bit7z#typedef-tstring)&& file )

Constructs a BitException object with the given message, and the specific file that failed.

_Parameters_:

- **message**: the message associated with the exception object.
- **code**: the HRESULT code associated with the exception object.
- **file**: the file that failed during the operation.<br/>

### BitException( const [std::string](https://en.cppreference.com/w/cpp/string/basic_string)& message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code )

Constructs a BitException object with the given message.

_Parameters_:

- **message**: the message associated with the exception object.
- **code**: the HRESULT code associated with the exception object.<br/>

### auto failedFiles() const noexcept -> const [FailedFiles](./bit7z#typedef-FailedFiles)&

Returns the vector of files that caused the exception to be thrown, along with the corresponding error codes.<br/>

### auto hresultCode() const noexcept -> HRESULT

Returns the HRESULT error code corresponding to the exception's [std::error_code](https://en.cppreference.com/w/cpp/error/error_code).<br/>

### auto nativeCode() const noexcept -> native_code_type

Returns the native error code (e.g., HRESULT on Windows, int elsewhere) corresponding to the exception's [std::error_code](https://en.cppreference.com/w/cpp/error/error_code).<br/>

### auto posixCode() const noexcept -> int

Returns the POSIX error code corresponding to the exception's [std::error_code](https://en.cppreference.com/w/cpp/error/error_code).<br/>
