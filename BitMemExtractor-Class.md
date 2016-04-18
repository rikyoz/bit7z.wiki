# BitMemExtractor class

The BitMemExtractor class allows to extract the content of in-memory archives. 

~~~~{.cpp}
#include "bitmemextractor.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitMemExtractor](#bitmemextractorconst-bit7zlibrary-lib-bitinformat-bitformat)( const Bit7zLibrary &lib, BitInFormat BitFormat ) |
|  | [extractionFormat](#bitinformat-extractionformat)(  ) |
| void | [setPassword](#void-setpasswordconst-wstring-password)( const wstring &password ) |
| void | [extract](#void-extractconst-vector-byte_t--in_buffer-const-wstring-out_dirl-const)( const vector< byte_t > &in_buffer, const wstring &out_dir=L"" ) const  |
| void | [extract](#void-extractconst-vector-byte_t--in_buffer-vector-byte_t--out_buffer-unsigned-int-index0-const)( const vector< byte_t > &in_buffer, vector< byte_t > &out_buffer, unsigned int index=0 ) const  |

## Member Function Documentation

#### BitMemExtractor( const Bit7zLibrary &lib, BitInFormat BitFormat )
Constructs a BitMemExtractor object. 

<br/>
#### void setPassword( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &password )
Sets up a password to be used to open the archives. 

<br/>
#### void extract( const [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &in_buffer, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_dir=L"" ) const 
Extracts the given buffer archive into the choosen directory. 

<br/>
#### void extract( const [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &in_buffer, [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &out_buffer, unsigned int index=0 ) const 
Extracts the given buffer archive into the output buffer. 

<br/>
