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
| const FailedFiles & | [failedFiles](#const-failedfiles--failedfiles-const-noexcept)() const noexcept |
| HRESULT | [hresultCode](#hresult-hresultcode-const-noexcept)() const noexcept |
| native_code_type | [nativeCode](#native_code_type-nativecode-const-noexcept)() const noexcept |
| int | [posixCode](#int-posixcode-const-noexcept)() const noexcept |

## Member Function Documentation

### BitException( const char* message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code, const [tstring](./bit7z#typedef-tstring)& file )

Constructs a BitException object with the given message, and the specific file that failed.

_Parameters_:

- **message**: the message associated with the exception object.
- **code**: the HRESULT code associated with the exception object.
- **file**: the file that failed during the operation.

---

### BitException( const char* message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code, [FailedFiles](./bit7z#typedef-FailedFiles)&& files = {} )

Constructs a BitException object with the given message, and the specific files that failed.

_Parameters_:

- **message**: the message associated with the exception object.
- **files**: the vector of files that failed, with the corresponding error codes.
- **code**: the HRESULT code associated with the exception object.

---

### BitException( const char* message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code, [tstring](./bit7z#typedef-tstring)&& file )

Constructs a BitException object with the given message, and the specific file that failed.

_Parameters_:

- **message**: the message associated with the exception object.
- **code**: the HRESULT code associated with the exception object.
- **file**: the file that failed during the operation.

---

### BitException( const [std::string](https://en.cppreference.com/w/cpp/string/basic_string)& message, [std::error_code](https://en.cppreference.com/w/cpp/error/error_code) code )

Constructs a BitException object with the given message.

_Parameters_:

- **message**: the message associated with the exception object.
- **code**: the HRESULT code associated with the exception object.

---

### const [FailedFiles](./bit7z#typedef-FailedFiles) & failedFiles() const noexcept

Returns the vector of files that caused the exception to be thrown, along with the corresponding error codes.

---

### HRESULT hresultCode() const noexcept

Returns the HRESULT error code corresponding to the exception's [std::error_code](https://en.cppreference.com/w/cpp/error/error_code).

---

### native_code_type nativeCode() const noexcept

Returns the native error code (e.g., HRESULT on Windows, int elsewhere) corresponding to the exception's [std::error_code](https://en.cppreference.com/w/cpp/error/error_code).

---

### int posixCode() const noexcept

Returns the POSIX error code corresponding to the exception's [std::error_code](https://en.cppreference.com/w/cpp/error/error_code).

---
