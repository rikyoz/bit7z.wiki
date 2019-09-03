The BitStreamExtractor class allows to extract the content of in-memory archives. 

```cpp
#include "bitstreamextractor.hpp"
```

_inherits from **[BitArchiveOpener](./BitArchiveOpener)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitStreamExtractor](#bitstreamextractor-const-bit7zlibrary-lib-const-bitinformat-formatbitformatauto-)( const Bit7zLibrary &lib, const BitInFormat &format=BitFormat::Auto ) |
| void | [extract](#void-extract-istream-in_stream-const-wstring-out_dirl--const)( istream &in_stream, const wstring &out_dir=L"" ) const |
| void | [extract](#void-extract-istream-in_stream-vector-byte_t--out_buffer-unsigned-int-index0--const)( istream &in_stream, vector< byte_t > &out_buffer, unsigned int index=0 ) const |
| void | [extract](#void-extract-istream-in_stream-ostream-out_stream-unsigned-int-index0--const)( istream &in_stream, ostream &out_stream, unsigned int index=0 ) const |
| void | [extract](#void-extract-istream-in_stream-map-wstring-vector-byte_t---out_map--const)( istream &in_stream, map< wstring, vector< byte_t > > &out_map ) const |
| void | [test](#void-test-istream-in_stream--const)( istream &in_stream ) const |
| const BitInFormat & | [format](#virtual-const-bitinformat--format-const-override)() const override |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat-const)() const |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const)() const |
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

#### BitStreamExtractor( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInFormat](./BitInFormat) &format=BitFormat::Auto )
Constructs a BitStreamExtractor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInFormat is required in order to know the format of the input archive.

**Note:** When bit7z is compiled using the BIT7Z_AUTO_FORMAT macro define, the format argument has default value BitFormat::Auto (automatic format detection of the input archive). On the other hand, when BIT7Z_AUTO_FORMAT is not defined (i.e. no auto format detection available) the format argument must be specified.

<br/>

#### void extract( [istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_dir=L"" ) const
Extracts the given stream archive into the choosen directory.

<br/>

#### void extract( [istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &out_buffer, unsigned int index=0 ) const
Extracts the given stream archive into the output buffer.

<br/>

#### void extract( [istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream, [ostream](http://www.cplusplus.com/reference/ostream/ostream/) &out_stream, unsigned int index=0 ) const
Extracts the given stream archive into the output standard stream.

<br/>

#### void extract( [istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream, [map](http://www.cplusplus.com/reference/map/map/)< wstring, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > > &out_[map](http://www.cplusplus.com/reference/map/map/) ) const
Extracts the given stream archive into a map of memory buffers, where keys are the paths of the files (inside the archive) and values are the corresponding decompressed contents.

<br/>

#### void test( [istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream ) const
Tests the given stream archive without extracting its content.

If the input archive is not valid, a BitException is thrown.

<br/>

#### [virtual] const [BitInFormat](./BitInFormat) & format() const override
Returns the archive format used by the archive opener. 

<br/>

#### const [BitInFormat](./BitInFormat) & extractionFormat() const
Returns the archive format used by the archive opener. 

<br/>

#### const [Bit7zLibrary](./Bit7zLibrary) & library() const
Returns the Bit7zLibrary object used by the handler. 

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

