The BitMemExtractor class allows to extract the content of in-memory archives. 

```cpp
#include "bitmemextractor.hpp"
```

_inherits from **[BitArchiveOpener](./BitArchiveOpener)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitMemExtractor](#bitmemextractor-const-bit7zlibrary-lib-const-bitinformat-format-)( const Bit7zLibrary &lib, const BitInFormat &format ) |
| void | [extract](#void-extract-const-vector-byte_t--in_buffer-const-wstring-out_dirl--const)( const vector< byte_t > &in_buffer, const wstring &out_dir=L"" ) const |
| void | [extract](#void-extract-const-vector-byte_t--in_buffer-vector-byte_t--out_buffer-unsigned-int-index0--const)( const vector< byte_t > &in_buffer, vector< byte_t > &out_buffer, unsigned int index=0 ) const |


## Member Function Documentation

#### BitMemExtractor( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInFormat](./BitInFormat) &format )
Constructs a BitMemExtractor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInFormat is required in order to know the format of the input archive.

<br/>

#### void extract( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_dir=L"" ) const
Extracts the given buffer archive into the choosen directory.

<br/>

#### void extract( const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &out_buffer, unsigned int index=0 ) const
Extracts the given buffer archive into the output buffer.

<br/>

