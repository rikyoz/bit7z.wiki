# BitExtractor class

The BitExtractor class allows to extract the content of various file archives. 

~~~~{.cpp}
#include "bitextractor.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitExtractor](#bitextractorconst-bit7zlibrary-lib-const-bitinformat-format)( const Bit7zLibrary &lib, const BitInFormat &format ) |
|  | [extractionFormat](#bitinformat-extractionformat)(  ) |
| void | [setPassword](#void-setpasswordconst-wstring-password)( const wstring &password ) |
| void | [extract](#void-extractconst-wstring-in_file-const-wstring-out_dirl-const)( const wstring &in_file, const wstring &out_dir=L"" ) const  |
| void | [extract](#void-extractconst-wstring-in_file-vector-byte_t--out_buffer-unsigned-int-index0)( const wstring &in_file, vector< byte_t > &out_buffer, unsigned int index=0 ) |

## Member Function Documentation

#### BitExtractor( const Bit7zLibrary &lib, const BitInFormat &format )
Constructs a BitExtractor object. 

<br/>
#### void setPassword( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &password )
Sets up a password to be used to open the archives. 

<br/>
#### void extract( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &in_file, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_dir=L"" ) const 
Extracts the given archive into the choosen directory. 

<br/>
#### void extract( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &in_file, [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &out_buffer, unsigned int index=0 )
Extracts the given archive into the output buffer. 

<br/>
