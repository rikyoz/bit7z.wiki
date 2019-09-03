The BitMemCompressor class allows to compress memory buffers to the filesystem or to other memory buffers. 
It let decide various properties of the produced archive file, such as the password protection and the compression level desired. 

```cpp
#include "bitmemcompressor.hpp"
```

_inherits from **[BitArchiveCreator](./BitArchiveCreator)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitMemCompressor](#bitmemcompressor-bit7zlibrary-const-lib-bitinoutformat-const-format-)( Bit7zLibrary const &lib, BitInOutFormat const &format ) |
| void | [compress](#void-compress-const-vector-byte_t--in_buffer-const-wstring-out_file-const-wstring-in_buffer_namel--const)( const vector< byte_t > &in_buffer, const wstring &out_file, const wstring &in_buffer_name=L"" ) const |
| void | [compress](#void-compress-const-vector-byte_t--in_buffer-vector-byte_t--out_buffer-const-wstring-in_buffer_namel--const)( const vector< byte_t > &in_buffer, vector< byte_t > &out_buffer, const wstring &in_buffer_name=L"" ) const |
| void | [compress](#void-compress-const-vector-byte_t--in_buffer-ostream-out_stream-const-wstring-in_buffer_namel--const)( const vector< byte_t > &in_buffer, ostream &out_stream, const wstring &in_buffer_name=L"" ) const |
| const BitInFormat & | [format](#virtual-const-bitinformat--format-const-override)() const override |
| const BitInOutFormat & | [compressionFormat](#const-bitinoutformat--compressionformat-const)() const |
| bool | [cryptHeaders](#bool-cryptheaders-const)() const |
| BitCompressionLevel | [compressionLevel](#bitcompressionlevel-compressionlevel-const)() const |
| BitCompressionMethod | [compressionMethod](#bitcompressionmethod-compressionmethod-const)() const |
| uint32_t | [dictionarySize](#uint32_t-dictionarysize-const)() const |
| bool | [solidMode](#bool-solidmode-const)() const |
| bool | [updateMode](#bool-updatemode-const)() const |
| uint64_t | [volumeSize](#uint64_t-volumesize-const)() const |
| void | [setPassword](#virtual-void-setpassword-const-wstring-password--override)( const wstring &password ) override |
| void | [setPassword](#void-setpassword-const-wstring-password-bool-crypt_headers-)( const wstring &password, bool crypt_headers ) |
| void | [setCompressionLevel](#void-setcompressionlevel-bitcompressionlevel-compression_level-)( BitCompressionLevel compression_level ) |
| void | [setCompressionMethod](#void-setcompressionmethod-bitcompressionmethod-compression_method-)( BitCompressionMethod compression_method ) |
| void | [setDictionarySize](#void-setdictionarysize-uint32_t-dictionary_size-)( uint32_t dictionary_size ) |
| void | [setSolidMode](#void-setsolidmode-bool-solid_mode-)( bool solid_mode ) |
| void | [setUpdateMode](#void-setupdatemode-bool-update_mode-)( bool update_mode ) |
| void | [setVolumeSize](#void-setvolumesize-uint64_t-size-)( uint64_t size ) |
| const Bit7zLibrary & | [library](#const-bit7zlibrary--library-const)() const |
| const wstring | [password](#const-wstring-password-const)() const |
| bool | [isPasswordDefined](#bool-ispassworddefined-const)() const |
| TotalCallback | [totalCallback](#totalcallback-totalcallback-const)() const |
| ProgressCallback | [progressCallback](#progresscallback-progresscallback-const)() const |
| RatioCallback | [ratioCallback](#ratiocallback-ratiocallback-const)() const |
| FileCallback | [fileCallback](#filecallback-filecallback-const)() const |
| PasswordCallback | [passwordCallback](#passwordcallback-passwordcallback-const)() const |
| void | [clearPassword](#void-clearpassword)() |
| void | [setTotalCallback](#void-settotalcallback-const-totalcallback-callback-)( const TotalCallback &callback ) |
| void | [setProgressCallback](#void-setprogresscallback-const-progresscallback-callback-)( const ProgressCallback &callback ) |
| void | [setRatioCallback](#void-setratiocallback-const-ratiocallback-callback-)( const RatioCallback &callback ) |
| void | [setFileCallback](#void-setfilecallback-const-filecallback-callback-)( const FileCallback &callback ) |
| void | [setPasswordCallback](#void-setpasswordcallback-const-passwordcallback-callback-)( const PasswordCallback &callback ) |


## Member Function Documentation

#### BitMemCompressor( [Bit7zLibrary](./Bit7zLibrary) const &lib, [BitInOutFormat](./BitInOutFormat) const &format )
Constructs a BitMemCompressor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInOutFormat is required in order to know the format of the output archive.

<br/>

#### void compress( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_file, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_buffer_name=L"" ) const
Compresses the given buffer to an archive on the filesystem.

<br/>

#### void compress( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &out_buffer, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_buffer_name=L"" ) const
Compresses the given input buffer to the output buffer.

**Note:** If the format of the output doesn't support in memory compression, a BitException is thrown.

<br/>

#### void compress( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, [ostream](http://www.cplusplus.com/reference/ostream/ostream/) &out_stream, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_buffer_name=L"" ) const
Compresses the given input buffer to the output standard stream.

**Note:** If the format of the output doesn't support in memory compression, a BitException is thrown.

<br/>

#### [virtual] const [BitInFormat](./BitInFormat) & format() const override
Returns the format used by the archive creator. 

<br/>

#### const [BitInOutFormat](./BitInOutFormat) & compressionFormat() const
Returns the format used by the archive creator. 

<br/>

#### bool cryptHeaders() const
Returns whether the creator crypts also the headers of archives or not 

<br/>

#### [BitCompressionLevel](./bit7z) compressionLevel() const
Returns the compression level used by the archive creator. 

<br/>

#### [BitCompressionMethod](./bit7z) compressionMethod() const
Returns the compression method used by the archive creator. 

<br/>

#### uint32_t dictionarySize() const
Returns the dictionary size used by the archive creator. 

<br/>

#### bool solidMode() const
Returns whether the archive creator uses solid compression or not. 

<br/>

#### bool updateMode() const
Returns whether the archive creator is allowed to update existing archives or not. 

<br/>

#### uint64_t volumeSize() const
Returns the size (in bytes) of the archive volume used by the creator (a 0 value means that all files are going in a single archive). 

<br/>

#### [virtual] void setPassword( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &password ) override
Sets up a password for the output archive.

When setting a password, the produced archive will be encrypted using the default cryptographic method of the output format. The option "crypt headers" remains unchanged, in contrast with what happens when calling the setPassword(wstring, bool) method.

**Note:** Calling setPassword when the output format doesn't support archive encryption (e.g. GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions and it has no effects on compression operations).

<br/>

#### void setPassword( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &password, bool crypt_headers )
Sets up a password for the output archive.

When setting a password, the produced archive will be encrypted using the default cryptographic method of the output format. If the format is 7z and the option "crypt_headers" is set to true, also the headers of the archive will be encrypted, resulting in a password request everytime the output file will be opened.

**Note:** Calling setPassword when the output format doesn't support archive encryption (e.g. GZip, BZip2, etc...) does not have any effects (in other words, it doesn't throw exceptions and it has no effects on compression operations).

<br/>

#### void setCompressionLevel( [BitCompressionLevel](./bit7z) compression_level )
Sets the compression level to be used when creating an archive.

<br/>

#### void setCompressionMethod( [BitCompressionMethod](./bit7z) compression_method )
Sets the compression method to be used when creating an archive.

<br/>

#### void setDictionarySize( uint32_t dictionary_size )
Sets the dictionary size to be used when creating an archive.

<br/>

#### void setSolidMode( bool solid_mode )
Sets whether to use solid compression or not.

**Note:** Setting the solid compression mode to true has effect only when using the 7z format with multiple input files.

<br/>

#### void setUpdateMode( bool update_mode )
Sets whether the creator can update existing archives or not.

**Note:** If false, an exception will be thrown in case a compression operation targets an existing archive.

<br/>

#### void setVolumeSize( uint64_t size )
Sets the size (in bytes) of the archive volumes.

**Note:** This setting has effects only when the destination archive is on filesystem.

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

