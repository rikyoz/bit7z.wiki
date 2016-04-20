# BitMemExtractor class

The BitMemExtractor class allows to extract the content of in-memory archives. 

~~~~{.cpp}
#include "bitmemextractor.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitMemExtractor](#bitmemextractor-const-bit7zlibrary-lib-const-bitinformat-format-)( const Bit7zLibrary &lib, const BitInFormat &format ) |
| const BitInFormat & | [extractionFormat](#const-bitinformat-extractionformat)() |
| void | [setPassword](#void-setpassword-const-wstring-password-)( const wstring &password ) |
| void | [extract](#void-extract-const-vector-byte_t--in_buffer-const-wstring-out_dirl--const)( const vector< byte_t > &in_buffer, const wstring &out_dir=L"" ) const  |
| void | [extract](#void-extract-const-vector-byte_t--in_buffer-vector-byte_t--out_buffer-unsigned-int-index0--const)( const vector< byte_t > &in_buffer, vector< byte_t > &out_buffer, unsigned int index=0 ) const  |

## Member Function Documentation

#### [BitMemExtractor](./BitMemExtractor-Class)( const [Bit7zLibrary](./Bit7zLibrary-Class) &lib, const [BitInFormat](./BitInFormat-Class) &format )
Constructs a BitMemExtractor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInFormat is required in order to know the format of the input archive.

<br/>
#### const [BitInFormat](./BitInFormat-Class)& extractionFormat()
Returns the archive format used by the extractor 

<br/>
#### void setPassword( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &password )
Sets up a password to be used to open the archives.

When setting a password, the opened archive will be decrypted using the default cryptographic method of the input format.

**Note:** Calling setPassword when the input archive is not encrypted does not have effect on the extraction process.

<br/>
#### void extract( const <a href="http://www.cplusplus.com/reference/vector/vector/" target="_blank">vector</a>< byte_t > &in_buffer, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &out_dir=L"" ) const 
Extracts the given buffer archive into the choosen directory.

<br/>
#### void extract( const <a href="http://www.cplusplus.com/reference/vector/vector/" target="_blank">vector</a>< byte_t > &in_buffer, <a href="http://www.cplusplus.com/reference/vector/vector/" target="_blank">vector</a>< byte_t > &out_buffer, unsigned int index=0 ) const 
Extracts the given buffer archive into the output buffer.

<br/>
