The [BitAbstractArchiveOpener](./BitAbstractArchiveOpener) abstract class represents a generic archive opener.

```cpp
#include <bit7z/bitabstractarchiveopener.hpp>
```

_inherits from **[BitAbstractArchiveHandler](./BitAbstractArchiveHandler)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
| const FileCallback & | [fileCallback](#const-filecallback--filecallback-const)() const |
| const BitInFormat &override | [format](#virtual-const-bitinformat-override-format-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const-noexcept)() const noexcept |
| const tstring & | [password](#const-tstring--password-const)() const |
| const PasswordCallback & | [passwordCallback](#const-passwordcallback--passwordcallback-const)() const |
| const ProgressCallback & | [progressCallback](#const-progresscallback--progresscallback-const)() const |
| const RatioCallback & | [ratioCallback](#const-ratiocallback--ratiocallback-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| const TotalCallback & | [totalCallback](#const-totalcallback--totalcallback-const)() const |

## Member Function Documentation

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

> [!NOTE]
> This is equivalent to calling setPassword(L"").

---

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.

---

### const [FileCallback](./bit7z#typedef-FileCallback) & fileCallback() const

Returns the current file callback.

---

### [virtual] const [BitInFormat](./BitInFormat) &override format() const noexcept

Returns the archive format used by the archive opener.

---

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.

---

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.

---

### [OverwriteMode](./bit7z#enum-class-OverwriteMode) overwriteMode() const noexcept

Returns the current OverwriteMode.

---

### const [tstring](./bit7z#typedef-tstring) & password() const

Returns the password used to open, extract, or encrypt the archive.

---

### const [PasswordCallback](./bit7z#typedef-PasswordCallback) & passwordCallback() const

Returns the current password callback.

---

### const [ProgressCallback](./bit7z#typedef-ProgressCallback) & progressCallback() const

Returns the current progress callback.

---

### const [RatioCallback](./bit7z#typedef-RatioCallback) & ratioCallback() const

Returns the current ratio callback.

---

### bool retainDirectories() const noexcept

Returns a boolean value indicating whether the directory structure must be preserved while extracting or compressing the archive.

---

### void setFileCallback( const [FileCallback](./bit7z#typedef-FileCallback)& callback )

Sets the function to be called when the current file being processed changes.

_Parameters_:

- **callback**: the file callback to be used.

---

### void setOverwriteMode( [OverwriteMode](./bit7z#enum-class-OverwriteMode) mode )

Sets how the handler should behave when it tries to output to an existing file or buffer.

_Parameters_:

- **mode**: the [OverwriteMode](./bit7z#enum-class-OverwriteMode) to be used by the handler.

---

### [virtual] void setPassword( const [tstring](./bit7z#typedef-tstring)& password )

Sets up a password to be used by the archive handler.
The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

> [!NOTE]
> Calling setPassword when the input archive is not encrypted does not have any effect on the extraction process.

> [!NOTE]
> Calling setPassword when the output format doesn't support archive encryption (e.g., GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions, and it has no effects on compression operations).

> [!NOTE]
> After a password has been set, it will be used for every subsequent operation. To disable the use of the password, you need to call the clearPassword method, which is equivalent to calling setPassword(L"").

_Parameters_:

- **password**: the password to be used.

---

### void setPasswordCallback( const [PasswordCallback](./bit7z#typedef-PasswordCallback)& callback )

Sets the function to be called when a password is needed to complete the ongoing operation.

_Parameters_:

- **callback**: the password callback to be used.

---

### void setProgressCallback( const [ProgressCallback](./bit7z#typedef-ProgressCallback)& callback )

Sets the function to be called when the processed size of the ongoing operation is updated.

> [!NOTE]
> The completion percentage of the current operation can be obtained by calculating `static_cast<int>((100.0 * processed_size) / total_size)`.

_Parameters_:

- **callback**: the progress callback to be used.

---

### void setRatioCallback( const [RatioCallback](./bit7z#typedef-RatioCallback)& callback )

Sets the function to be called when the input processed size and current output size of the ongoing operation are known.

> [!NOTE]
> The ratio percentage of a compression operation can be obtained by calculating `static_cast<int>((100.0 * output_size) / input_size)`.

_Parameters_:

- **callback**: the ratio callback to be used.

---

### void setRetainDirectories( bool retain ) noexcept

Sets whether the operations' output will preserve the input's directory structure or not.

_Parameters_:

- **retain**: the setting for preserving or not the input directory structure

---

### void setTotalCallback( const [TotalCallback](./bit7z#typedef-TotalCallback)& callback )

Sets the function to be called when the total size of an operation is available.

_Parameters_:

- **callback**: the total callback to be used.

---

### const [TotalCallback](./bit7z#typedef-TotalCallback) & totalCallback() const

Returns the current total callback.

---
