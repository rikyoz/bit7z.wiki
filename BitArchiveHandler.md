Abstract class representing a generic archive handler. 

```cpp
#include "bitarchivehandler.hpp"
```

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitArchiveHandler](#bitarchivehandler-const-bit7zlibrary-lib-)( const Bit7zLibrary &lib ) |
|  | [~BitArchiveHandler](#pure-virtual-bitarchivehandler)() |
| const wstring | [password](#const-wstring-password-const)() const |
| bool | [isPasswordDefined](#bool-ispassworddefined-const)() const |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| void | [setPassword](#virtual-void-setpassword-const-wstring-password-)( const wstring &password ) |
| void | [clearPassword](#void-clearpassword)() |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback &callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback &callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback &callback ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback &callback ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback &callback ) |


## Member Function Documentation

#### BitArchiveHandler( const [Bit7zLibrary](./Bit7zLibrary) &lib )
<br/>

#### [pure virtual] ~BitArchiveHandler()
<br/>

#### const wstring password() const
Returns the password used to open, extract or encrypt the archive. 

<br/>

#### bool isPasswordDefined() const
Returns true if a password is defined, false otherwise. 

<br/>

#### [TotalCallback](./bit7z) totalCallback() const
Returns the current total callback. 

<br/>

#### [ProgressCallback](./bit7z) progressCallback() const
Returns the current progress callback. 

<br/>

#### [RatioCallback](./bit7z) ratioCallback() const
Returns the current ratio callback. 

<br/>

#### [FileCallback](./bit7z) fileCallback() const
Returns the current file callback. 

<br/>

#### [PasswordCallback](./bit7z) passwordCallback() const
Returns the current password callback. 

<br/>

#### [virtual] void setPassword( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &password )
Sets up a password to be used by the archive handler.

The password will be used to encrypt/decrypt archives by using the default cryptographic method of the archive format.

**Note:** Calling setPassword when the input archive is not encrypted does not have effect on the extraction process.

<br/>

#### void clearPassword()
Clear the current password used by the handler.

Calling clearPassword() will disable the encryption/decryption of archives.

**Note:** This is equivalent to calling setPassword(L""). 

<br/>

#### void setTotalCallback( const [TotalCallback](./bit7z) &callback )
Sets the callback to be called when the total size of an operation is available.

<br/>

#### void setProgressCallback( const [ProgressCallback](./bit7z) &callback )
Sets the callback to be called when the processed size of the ongoing operation is updated.

**Note:** The percentage of completition of the current operation can be obtained by calculating static_cast<int>( ( 100.0 * processed_size ) / total_size ).

<br/>

#### void setRatioCallback( const [RatioCallback](./bit7z) &callback )
Sets the callback to be called when the input processed size and current output size of the ongoing operation are known.

**Note:** The ratio percentage of a compression operation can be obtained by calculating static_cast<int>( ( 100.0 * output_size ) / input_size ).

<br/>

#### void setFileCallback( const [FileCallback](./bit7z) &callback )
Sets the callback to be called when the currently file being processed changes.

<br/>

#### void setPasswordCallback( const [PasswordCallback](./bit7z) &callback )
Sets the callback to be called when a password is needed to complete the ongoing operation.

<br/>

