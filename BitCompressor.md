The BitCompressor class allows to compress files and directories into file archives. 
It let decide various properties of the produced archive file, such as the password protection and the compression level desired. 

```cpp
#include "bitcompressor.hpp"
```

_inherits from **[BitArchiveCreator](./BitArchiveCreator)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitCompressor](#bitcompressor-const-bit7zlibrary-lib-const-bitinoutformat-format-)( const Bit7zLibrary &lib, const BitInOutFormat &format ) |
| void | [compress](#void-compress-const-vector-wstring--in_paths-const-wstring-out_archive--const)( const vector< wstring > &in_paths, const wstring &out_archive ) const |
| void | [compress](#void-compress-const-map-wstring-wstring--in_paths-const-wstring-out_archive--const)( const map< wstring, wstring > &in_paths, const wstring &out_archive ) const |
| void | [compressFile](#void-compressfile-const-wstring-in_file-const-wstring-out_archive--const)( const wstring &in_file, const wstring &out_archive ) const |
| void | [compressFiles](#void-compressfiles-const-vector-wstring--in_files-const-wstring-out_archive--const)( const vector< wstring > &in_files, const wstring &out_archive ) const |
| void | [compressFiles](#void-compressfiles-const-wstring-in_dir-const-wstring-out_archive-bool-recursivetrue-const-wstring-filterl--const)( const wstring &in_dir, const wstring &out_archive, bool recursive=true, const wstring &filter=L"*.*" ) const |
| void | [compressDirectory](#void-compressdirectory-const-wstring-in_dir-const-wstring-out_archive--const)( const wstring &in_dir, const wstring &out_archive ) const |
| void | [compressFile](#void-compressfile-const-wstring-in_file-vector-byte_t--out_buffer--const)( const wstring &in_file, vector< byte_t > &out_buffer ) const |


## Member Function Documentation

#### BitCompressor( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInOutFormat](./BitInOutFormat) &format )
Constructs a BitCompressor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInOutFormat is required in order to know the format of the output archive.

<br/>

#### void compress( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [wstring](http://www.cplusplus.com/reference/string/wstring/) > &in_paths, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive ) const
Compresses the given files or directories.

The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem.

<br/>

#### void compress( const [map](http://www.cplusplus.com/reference/map/map/)< wstring, [wstring](http://www.cplusplus.com/reference/string/wstring/) > &in_paths, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive ) const
Compresses the given files or directories using the specified aliases.

The items in the first argument must be the relative or absolute paths to files or directories existing on the filesystem. Each pair of the map must follow the following format: {L"path to file in the filesystem", L"alias path in the archive"}.

<br/>

#### void compressFile( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive ) const
Compresses a single file.

<br/>

#### void compressFiles( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [wstring](http://www.cplusplus.com/reference/string/wstring/) > &in_files, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive ) const
Compresses a group of files.

**Note:** Any path to a directory or to a not-existing file will be ignored!

<br/>

#### void compressFiles( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_dir, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive, bool recursive=true, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &filter=L"*.*" ) const
Compresses the files contained in a directory.

<br/>

#### void compressDirectory( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_dir, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive ) const
Compresses an entire directory.

**Note:** This method is equivalent to compressFiles with filter set to L"".

<br/>

#### void compressFile( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &out_buffer ) const
Compresses the input file to the output buffer.

**Note:** If the format of the output doesn't support in memory compression, a BitException is thrown.

<br/>

