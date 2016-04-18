# BitCompressor class

The BitCompressor class allows to compress files and directories. 
It let decide various properties of the produced archive file, such as the password protection and the compression level desired. 

~~~~{.cpp}
#include "bitcompressor.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitCompressor](#bitcompressorconst-bit7zlibrary-lib-const-bitinoutformat-format)( const Bit7zLibrary &lib, const BitInOutFormat &format ) |
| const  | [compressionFormat](#const-bitinoutformat-compressionformat)(  ) |
| void | [setPassword](#void-setpasswordconst-wstring-password-bool-crypt_headersfalse)( const wstring &password, bool crypt_headers=false ) |
| void | [setCompressionLevel](#void-setcompressionlevelbitcompressionlevel-compression_level)( BitCompressionLevel compression_level ) |
| void | [setSolidMode](#void-setsolidmodebool-solid_mode)( bool solid_mode ) |
| void | [compress](#void-compressconst-vector-wstring--in_paths-const-wstring-out_archive-const)( const vector< wstring > &in_paths, const wstring &out_archive ) const  |
| void | [compressFile](#void-compressfileconst-wstring-in_file-const-wstring-out_archive-const)( const wstring &in_file, const wstring &out_archive ) const  |
| void | [compressFiles](#void-compressfilesconst-vector-wstring--in_files-const-wstring-out_archive-const)( const vector< wstring > &in_files, const wstring &out_archive ) const  |
| void | [compressFiles](#void-compressfilesconst-wstring-in_dir-const-wstring-out_archive-const-wstring-filterl-bool-recursivetrue-const)( const wstring &in_dir, const wstring &out_archive, const wstring &filter=L"*", bool recursive=true ) const  |
| void | [compressDirectory](#void-compressdirectoryconst-wstring-in_dir-const-wstring-out_archive-bool-recursivetrue-const)( const wstring &in_dir, const wstring &out_archive, bool recursive=true ) const  |
| void | [compressFile](#void-compressfileconst-wstring-in_file-vector-byte_t--out_buffer-const)( const wstring &in_file, vector< byte_t > &out_buffer ) const  |

## Member Function Documentation

#### BitCompressor( const Bit7zLibrary &lib, const BitInOutFormat &format )
Constructs a BitCompressor object. 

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
#### void compress( const [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) > &in_paths, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_archive ) const 
Compresses the given files or directories. 

<br/>
#### void compressFile( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &in_file, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_archive ) const 
Compresses a single file. 

<br/>
#### void compressFiles( const [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) > &in_files, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_archive ) const 
Compresses a group of files. 

<br/>
#### void compressFiles( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &in_dir, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_archive, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &filter=L"*", bool recursive=true ) const 
Compresses the files contained in a directory. 

<br/>
#### void compressDirectory( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &in_dir, const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &out_archive, bool recursive=true ) const 
Compresses an entire directory. 

<br/>
#### void compressFile( const [**wstring**]( http://www.cplusplus.com/reference/string/wstring/ ) &in_file, [**vector**]( http://www.cplusplus.com/reference/vector/vector/ )< byte_t > &out_buffer ) const 
Compresses a file to memory buffer. 

<br/>
