
```cpp
#include "bitinputarchive.hpp"
```

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitInputArchive](#bitinputarchive-const-bitarchivehandler-handler-const-wstring-in_file-)( const BitArchiveHandler &handler, const wstring &in_file ) |
|  | [BitInputArchive](#bitinputarchive-const-bitarchivehandler-handler-const-vector-byte_t--in_buffer-)( const BitArchiveHandler &handler, const vector< byte_t > &in_buffer ) |
|  | [BitInputArchive](#bitinputarchive-const-bitarchivehandler-handler-stdistream-in_stream-)( const BitArchiveHandler &handler, std::istream &in_stream ) |
|  | [~BitInputArchive](#virtual-bitinputarchive)() |
| const BitInFormat & | [detectedFormat](#const-bitinformat--detectedformat-const)() const |
| BitPropVariant | [getArchiveProperty](#bitpropvariant-getarchiveproperty-bitproperty-property--const)( BitProperty property ) const |
| BitPropVariant | [getItemProperty](#bitpropvariant-getitemproperty-uint32_t-index-bitproperty-property--const)( uint32_t index, BitProperty property ) const |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| bool | [isItemFolder](#bool-isitemfolder-uint32_t-index--const)( uint32_t index ) const |
| bool | [isItemEncrypted](#bool-isitemencrypted-uint32_t-index--const)( uint32_t index ) const |


## Member Function Documentation

#### BitInputArchive( const [BitArchiveHandler](./BitArchiveHandler) &handler, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file )
<br/>

#### BitInputArchive( const [BitArchiveHandler](./BitArchiveHandler) &handler, const [vector](http://www.cplusplus.com/reference/vector/vector/)< [byte_t](./bit7z) > &in_buffer )
<br/>

#### BitInputArchive( const [BitArchiveHandler](./BitArchiveHandler) &handler, std::[istream](http://www.cplusplus.com/reference/istream/istream/) &in_stream )
<br/>

#### [virtual] ~BitInputArchive()
<br/>

#### const [BitInFormat](./BitInFormat) & detectedFormat() const
Returns the detected format of the file. 

<br/>

#### [BitPropVariant](./BitPropVariant) getArchiveProperty( [BitProperty](./bit7z) property ) const
Gets the specified archive property.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified. 

<br/>

#### [BitPropVariant](./BitPropVariant) getItemProperty( uint32_t index, [BitProperty](./bit7z) property ) const
Gets the specified property of an item in the archive.

Returns the current value of the item property or an empty BitPropVariant if the item has no value for the property. 

<br/>

#### uint32_t itemsCount() const
Returns the number of items contained in the archive. 

<br/>

#### bool isItemFolder( uint32_t index ) const
Returns true if and only if the item at index is a folder. 

<br/>

#### bool isItemEncrypted( uint32_t index ) const
Returns true if and only if the item at index is encrypted. 

<br/>

