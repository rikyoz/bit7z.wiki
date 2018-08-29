The BitExtractor class allows to extract the content of file archives. 

```cpp
#include "bitextractor.hpp"
```

_inherits from **[BitArchiveOpener](./BitArchiveOpener)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitExtractor](#bitextractor-const-bit7zlibrary-lib-const-bitinformat-format-)( const Bit7zLibrary &lib, const BitInFormat &format ) |
| void | [extract](#void-extract-const-wstring-in_file-const-wstring-out_dirl--const)( const wstring &in_file, const wstring &out_dir=L"" ) const |
| void | [extractMatching](#void-extractmatching-const-wstring-in_file-const-wstring-item_filter-const-wstring-out_dirl--const)( const wstring &in_file, const wstring &item_filter, const wstring &out_dir=L"" ) const |
| void | [extractItems](#void-extractitems-const-wstring-in_file-const-vector-uint32_t--indices-const-wstring-out_dirl--const)( const wstring &in_file, const vector< uint32_t > &indices, const wstring &out_dir=L"" ) const |
| void | [extract](#void-extract-const-wstring-in_file-vector-byte_t--out_buffer-unsigned-int-index0-)( const wstring &in_file, vector< byte_t > &out_buffer, unsigned int index=0 ) |
| void | [test](#void-test-const-wstring-in_file-)( const wstring &in_file ) |


## Member Function Documentation

#### BitExtractor( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInFormat](./BitInFormat) &format )
Constructs a BitExtractor object.

The Bit7zLibrary parameter is needed in order to have access to the functionalities of the 7z DLLs. On the other hand, the BitInFormat is required in order to know the format of the input archive.

<br/>

#### void extract( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_dir=L"" ) const
Extracts the given archive into the choosen directory.

<br/>

#### void extractMatching( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &item_filter, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_dir=L"" ) const
Extracts the matching files in the given archive into the choosen directory.

<br/>

#### void extractItems( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, const [vector](http://www.cplusplus.com/reference/vector/vector/)< uint32_t > &indices, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &out_dir=L"" ) const
Extracts the specified items in the given archive into the choosen directory.

<br/>

#### void extract( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &out_buffer, unsigned int index=0 )
Extracts the given archive into the output buffer.

<br/>

#### void test( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file )
Tests the given archive without extracting its content.

If the input archive is not valid, a BitException is thrown!

<br/>

