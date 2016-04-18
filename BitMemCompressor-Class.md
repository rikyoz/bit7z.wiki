# BitMemCompressor class

The BitMemCompressor class allows to compress memory buffers to the filesystem or to other memory buffers. 
It let decide various properties of the produced archive file, such as the password protection and the compression level desired. 

~~~~{.cpp}
#include "bitmemcompressor.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitMemCompressor](#bitmemcompressorbit7zlibrary-const-lib-bitinoutformat-const-format)( Bit7zLibrary const &lib, BitInOutFormat const &format ) |
|  | [compressionFormat](#bitinoutformat-compressionformat)(  ) |
| void | [setPassword](#void-setpasswordconst-wstring-password-bool-crypt_headersfalse)( const wstring &password, bool crypt_headers=false ) |
| void | [setCompressionLevel](#void-setcompressionlevelbitcompressionlevel-compression_level)( BitCompressionLevel compression_level ) |
| void | [setSolidMode](#void-setsolidmodebool-solid_mode)( bool solid_mode ) |
| void | [compress](#void-compressconst-vector-byte_t--in_buffer-const-wstring-out_archive-wstring-in_buffer_namel-const)( const vector< byte_t > &in_buffer, const wstring &out_archive, wstring in_buffer_name=L"" ) const  |
| void | [compress](#void-compressconst-vector-byte_t--in_buffer-vector-byte_t--out_buffer-wstring-in_buffer_namel-const)( const vector< byte_t > &in_buffer, vector< byte_t > &out_buffer, wstring in_buffer_name=L"" ) const  |

## Member Function Documentation

#### BitMemCompressor( Bit7zLibrary const &lib, BitInOutFormat const &format )
Constructs a BitMemCompressor object. 

<br/>
#### void setPassword( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &password, bool crypt_headers=false )
Sets up a password for the output archive. 

<br/>
#### void setCompressionLevel( BitCompressionLevel compression_level )
Sets the compression level to use when creating an archive. 

<br/>
#### void setSolidMode( bool solid_mode )
Sets whether to use solid compression or not. 

<br/>
#### void compress( const [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &in_buffer, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_archive, [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) in_buffer_name=L"" ) const 
Compresses the given buffer to an archive on the filesystem. 

<br/>
#### void compress( const [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &in_buffer, [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &out_buffer, [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) in_buffer_name=L"" ) const 
Compresses the given input buffer to the output buffer. 

<br/>
