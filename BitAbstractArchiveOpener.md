The [BitAbstractArchiveOpener](./BitAbstractArchiveOpener) abstract class represents a generic archive opener.

```cpp
#include <bit7z/bitabstractarchiveopener.hpp>
```

_inherits from **[BitAbstractArchiveHandler](./BitAbstractArchiveHandler)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| const BitInFormat & | [format](#virtual-const-bitinformat--format-const-noexcept-override)() const noexcept override |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const-noexcept)() const noexcept |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const-noexcept)() const noexcept |
| tstring | [password](#tstring-password-const)() const |
| bool | [retainDirectories](#bool-retaindirectories-const-noexcept)() const noexcept |
| bool | [isPasswordDefined](#bool-ispassworddefined-const-noexcept)() const noexcept |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| OverwriteMode | [overwriteMode](#overwritemode-overwritemode-const)() const |
| void | [setPassword](#virtual-void-setpassword-const-tstring-password-)( const tstring& password ) |
| void | [clearPassword](#void-clearpassword-noexcept)() noexcept |
| void | [setRetainDirectories](#void-setretaindirectories-bool-retain--noexcept)( bool retain ) noexcept |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback& callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback& callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback& callback ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback& callback ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback& callback ) |
| void | [setOverwriteMode](#void-setoverwritemode-overwritemode-mode-)( OverwriteMode mode ) |

## Member Function Documentation

### [virtual] const [BitInFormat](./BitInFormat) & format() const noexcept override

Returns the archive format used by the archive opener.<br/>

### const [BitInFormat](./BitInFormat) & extractionFormat() const noexcept

Returns the archive format used by the archive opener.<br/>

### const [Bit7zLibrary](./Bit7zLibrary) & library() const noexcept

Returns the Bit7zLibrary object used by the handler.<br/>

### [tstring](./bit7z) password() const

Returns the password used to open, extract, or encrypt the archive.<br/>

### bool retainDirectories() const noexcept

Returns a boolean value indicating whether the directory structure must be preserved while extracting or compressing the archive.<br/>

### bool isPasswordDefined() const noexcept

Returns a boolean value indicating whether a password is defined or not.<br/>

### [TotalCallback](./bit7z) totalCallback() const

Returns the current total callback.<br/>

### [ProgressCallback](./bit7z) progressCallback() const

Returns the current progress callback.<br/>

### [RatioCallback](./bit7z) ratioCallback() const

Returns the current ratio callback.<br/>

### [FileCallback](./bit7z) fileCallback() const

Returns the current file callback.<br/>

### [PasswordCallback](./bit7z) passwordCallback() const

Returns the current password callback.<br/>

### [OverwriteMode](./bit7z) overwriteMode() const

Returns the current OverwriteMode.<br/>

### [virtual] void setPassword( const [tstring](./bit7z)& password )

Sets up a password to be used by the archive handler.
The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

**Note:** Calling setPassword when the input archive is not encrypted does not have any effect on the extraction process.

_Parameters_:

- **password**: the password to be used.<br/>

### void clearPassword() noexcept

Clear the current password used by the handler.
Calling clearPassword() will disable the encryption/decryption of archives.

**Note:** This is equivalent to calling setPassword(L"").<br/>

### void setRetainDirectories( bool retain ) noexcept

Sets whether the operations' output will preserve the input's directory structure or not.

_Parameters_:

- **retain**: the setting for preserving or not the input directory structure<br/>

### void setTotalCallback( const [TotalCallback](./bit7z)& callback )

Sets the function to be called when the total size of an operation is available.

_Parameters_:

- **callback**: the total callback to be used.<br/>

### void setProgressCallback( const [ProgressCallback](./bit7z)& callback )

Sets the function to be called when the processed size of the ongoing operation is updated.

**Note:** The completion percentage of the current operation can be obtained by calculating `static_cast<int>( ( 100.0 * processed_size ) / total_size )`.

_Parameters_:

- **callback**: the progress callback to be used.<br/>

### void setRatioCallback( const [RatioCallback](./bit7z)& callback )

Sets the function to be called when the input processed size and current output size of the ongoing operation are known.

**Note:** The ratio percentage of a compression operation can be obtained by calculating `static_cast<int>( ( 100.0 * output_size ) / input_size )`.

_Parameters_:

- **callback**: the ratio callback to be used.<br/>

### void setFileCallback( const [FileCallback](./bit7z)& callback )

Sets the function to be called when the current file being processed changes.

_Parameters_:

- **callback**: the file callback to be used.<br/>

### void setPasswordCallback( const [PasswordCallback](./bit7z)& callback )

Sets the function to be called when a password is needed to complete the ongoing operation.

_Parameters_:

- **callback**: the password callback to be used.<br/>

### void setOverwriteMode( [OverwriteMode](./bit7z) mode )

Sets how the handler should behave when it tries to output to an existing file or buffer.

_Parameters_:

- **mode**: the [OverwriteMode](./bit7z) to be used by the handler.<br/>
