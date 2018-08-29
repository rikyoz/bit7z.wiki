The BitArchiveInfo class allows to retrieve metadata information of archives and their content.

```cpp
#include "bitarchiveinfo.hpp"
```

_inherits from **[BitArchiveOpener](./BitArchiveOpener)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitArchiveInfo](#bitarchiveinfo-const-bit7zlibrary-lib-const-wstring-in_file-const-bitinformat-format-)( const Bit7zLibrary &lib, const wstring &in_file, const BitInFormat &format ) |
|  | [~BitArchiveInfo](#virtual-bitarchiveinfo-override)() override |
|  | [getArchiveProperty](#getarchiveproperty-bitproperty-property--const)( BitProperty property ) const |
|  | [getItemProperty](#getitemproperty-uint32_t-index-bitproperty-property--const)( uint32_t index, BitProperty property ) const |
| map< BitProperty, BitPropVariant > | [archiveProperties](#map-bitproperty-bitpropvariant--archiveproperties-const)() const |
| vector< BitArchiveItem > | [items](#vector-bitarchiveitem--items-const)() const |
| uint32_t | [itemsCount](#uint32_t-itemscount-const)() const |
| uint32_t | [foldersCount](#uint32_t-folderscount-const)() const |
| uint32_t | [filesCount](#uint32_t-filescount-const)() const |
| uint64_t | [size](#uint64_t-size-const)() const |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |


## Member Function Documentation

#### BitArchiveInfo( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &in_file, const [BitInFormat](./BitInFormat) &format )
Constructs a BitArchiveInfo object, opening the input file.

<br/>

#### [virtual] ~BitArchiveInfo() override
BitArchiveInfo destructor.

**Note:** It releases the input archive file.

<br/>

#### getArchiveProperty( [BitProperty](./bit7z) property ) const
Gets the specified archive property.

Returns the current value of the archive property or an empty BitPropVariant if no value is specified.

<br/>

#### getItemProperty( uint32_t index, [BitProperty](./bit7z) property ) const
Gets the specified property of an item in the archive.

Returns the current value of the item property or an empty BitPropVariant if no value is specified.

<br/>

#### map< [BitProperty](./bit7z), BitPropVariant > archiveProperties() const
Returns a map of all the available (i.e. non empty) archive properties and their respective values.

<br/>

#### vector< [BitArchiveItem](./BitArchiveItem) > items() const
Returns a vector of all the archive items as BitArchiveItem objects.

<br/>

#### uint32_t itemsCount() const
Returns the number of items contained in the archive.

<br/>

#### uint32_t foldersCount() const
Returns the number of folders contained in the archive.

<br/>

#### uint32_t filesCount() const
Returns the number of files contained in the archive.

<br/>

#### uint64_t size() const
Returns the total uncompressed size of the archive content.

<br/>

#### uint64_t packSize() const
Returns the total compressed size of the archive content.

<br/>

