The BitCompressor class allows to compress files and directories. 
It let decide various properties of the produced archive file, such as the password protection and the compression level desired. 

~~~~{.cpp}
#include "bitcompressor.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitCompressor](#bitcompressor-const-bit7zlibrary-lib-const-bitinoutformat-format-)( const Bit7zLibrary &lib, const BitInOutFormat &format ) |
| const BitInOutFormat & | [compressionFormat](#const-bitinoutformat-compressionformat)() |
| void | [setPassword](#void-setpassword-const-wstring-password-bool-crypt_headersfalse-)( const wstring &password, bool crypt_headers=false ) |
| void | [setCompressionLevel](#void-setcompressionlevel-bitcompressionlevel-compression_level-)( BitCompressionLevel compression_level ) |
| void | [setSolidMode](#void-setsolidmode-bool-solid_mode-)( bool solid_mode ) |
| void | [compress](#void-compress-const-vector-wstring--in_paths-const-wstring-out_archive--const)( const vector< wstring > &in_paths, const wstring &out_archive ) const  |
| void | [compressFile](#void-compressfile-const-wstring-in_file-const-wstring-out_archive--const)( const wstring &in_file, const wstring &out_archive ) const  |
| void | [compressFiles](#void-compressfiles-const-vector-wstring--in_files-const-wstring-out_archive--const)( const vector< wstring > &in_files, const wstring &out_archive ) const  |
| void | [compressFiles](#void-compressfiles-const-wstring-in_dir-const-wstring-out_archive-const-wstring-filterl-bool-recursivetrue--const)( const wstring &in_dir, const wstring &out_archive, const wstring &filter=L"*", bool recursive=true ) const  |
| void | [compressDirectory](#void-compressdirectory-const-wstring-in_dir-const-wstring-out_archive-bool-recursivetrue--const)( const wstring &in_dir, const wstring &out_archive, bool recursive=true ) const  |
| void | [compressFile](#void-compressfile-const-wstring-in_file-vector-byte_t--out_buffer--const)( const wstring &in_file, vector< byte_t > &out_buffer ) const  |

## Member Function Documentation

#### [BitCompressor](./BitCompressor)( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInOutFormat](./BitInOutFormat) &format )
Constructs a BitCompressor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInOutFormat is required in order to know the format of the output archive.

<br/>
#### const [BitInOutFormat](./BitInOutFormat)& compressionFormat()
Returns the archive format used by the compressor 

<br/>
#### void setPassword( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &password, bool crypt_headers=false )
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
#### void compress( const <a href="http://www.cplusplus.com/reference/vector/vector/" target="_blank">vector</a>< <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> > &in_paths, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &out_archive ) const 
Compresses the given files or directories.

The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem.

<br/>
#### void compressFile( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &in_file, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &out_archive ) const 
Compresses a single file.

<br/>
#### void compressFiles( const <a href="http://www.cplusplus.com/reference/vector/vector/" target="_blank">vector</a>< <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> > &in_files, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &out_archive ) const 
Compresses a group of files.

**Note:** Any path to a directory or to a not-existing file will be ignored!

<br/>
#### void compressFiles( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &in_dir, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &out_archive, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &filter=L"*", bool recursive=true ) const 
Compresses the files contained in a directory.

<br/>
#### void compressDirectory( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &in_dir, const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &out_archive, bool recursive=true ) const 
Compresses an entire directory.

**Note:** This method is equivalent to compressFiles with filter set to L"*"

<br/>
#### void compressFile( const <a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &in_file, <a href="http://www.cplusplus.com/reference/vector/vector/" target="_blank">vector</a>< [byte_t](./bit7z) > &out_buffer ) const 
Compresses the input file to the output buffer.

**Note:** If the format of the output archive doesn't support in memory compression, a BitException is thrown

<br/>
