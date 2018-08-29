Abstract class representing a generic archive creator. 

```cpp
#include "bitarchivecreator.hpp"
```

_inherits from **[BitArchiveHandler](./BitArchiveHandler)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitArchiveCreator](#bitarchivecreator-const-bit7zlibrary-lib-const-bitinoutformat-format-)( const Bit7zLibrary &lib, const BitInOutFormat &format ) |
|  | [~BitArchiveCreator](#pure-virtual-bitarchivecreator-override0)() override=0 |
| const BitInOutFormat & | [compressionFormat](#const-bitinoutformat--compressionformat)() |
| bool | [cryptHeaders](#bool-cryptheaders-const)() const |
| BitCompressionLevel | [compressionLevel](#bitcompressionlevel-compressionlevel-const)() const |
| bool | [solidMode](#bool-solidmode-const)() const |
| uint64_t | [volumeSize](#uint64_t-volumesize-const)() const |
| void | [setPassword](#virtual-void-setpassword-const-wstring-password--override)( const wstring &password ) override |
| void | [setPassword](#void-setpassword-const-wstring-password-bool-crypt_headers-)( const wstring &password, bool crypt_headers ) |
| void | [setCompressionLevel](#void-setcompressionlevel-bitcompressionlevel-compression_level-)( BitCompressionLevel compression_level ) |
| void | [setSolidMode](#void-setsolidmode-bool-solid_mode-)( bool solid_mode ) |
| void | [setVolumeSize](#void-setvolumesize-uint64_t-size-)( uint64_t size ) |


## Member Function Documentation

#### BitArchiveCreator( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInOutFormat](./BitInOutFormat) &format )
<br/>

#### [pure virtual] ~BitArchiveCreator() override=0
<br/>

#### const [BitInOutFormat](./BitInOutFormat) & compressionFormat()
Returns the format used by the archive creator. 

<br/>

#### bool cryptHeaders() const
Returns whether the creator crypts also the headers of archives or not 

<br/>

#### [BitCompressionLevel](./bit7z) compressionLevel() const
Returns the compression level used by the archive creator. 

<br/>

#### bool solidMode() const
Returns whether the archive creator uses solid compression or not. 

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
Sets the compression level to use when creating an archive.

<br/>

#### void setSolidMode( bool solid_mode )
Sets whether to use solid compression or not.

**Note:** Setting the solid compression mode to true has effect only when using the 7z format.

<br/>

#### void setVolumeSize( uint64_t size )
Sets the size (in bytes) of the archive volumes.

**Note:** This setting has effects only when the destination archive is on filesystem.

<br/>

