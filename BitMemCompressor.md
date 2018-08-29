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
| void | [compress](#void-compress-const-vector-byte_t--in_buffer-const-wstring-out_archive-wstring-in_buffer_namel--const)( const vector< byte_t > &in_buffer, const wstring &out_archive, wstring in_buffer_name=L"" ) const |
| void | [compress](#void-compress-const-vector-byte_t--in_buffer-vector-byte_t--out_buffer-const-wstring-in_buffer_namel--const)( const vector< byte_t > &in_buffer, vector< byte_t > &out_buffer, const wstring &in_buffer_name=L"" ) const |


## Member Function Documentation

#### BitMemCompressor( [Bit7zLibrary](./Bit7zLibrary) const &lib, [BitInOutFormat](./BitInOutFormat) const &format )
Constructs a BitMemCompressor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInOutFormat is required in order to know the format of the output archive.

<br/>

#### void compress( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_archive, [wstring](http://www.cplusplus.com/reference/string/wstring/) in_buffer_name=L"" ) const
Compresses the given buffer to an archive on the filesystem.

<br/>

#### void compress( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &out_buffer, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_buffer_name=L"" ) const
Compresses the given input buffer to the output buffer.

**Note:** If the format of the output doesn't support in memory compression, a BitException is thrown.

<br/>

