The BitArchiveItem class represents an item contained in an archive and contains all its properties. 

```cpp
#include "bitarchiveitem.hpp"
```

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [~BitArchiveItem](#virtual-bitarchiveitem)() |
| uint32_t | [index](#uint32_t-index-const)() const |
| bool | [isDir](#bool-isdir-const)() const |
| wstring | [name](#wstring-name-const)() const |
| wstring | [extension](#wstring-extension-const)() const |
| wstring | [path](#wstring-path-const)() const |
| uint64_t | [size](#uint64_t-size-const)() const |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |
| bool | [isEncrypted](#bool-isencrypted-const)() const |
| BitPropVariant | [getProperty](#bitpropvariant-getproperty-bitproperty-property--const)( BitProperty property ) const |
| map< BitProperty, BitPropVariant > | [itemProperties](#map-bitproperty-bitpropvariant--itemproperties-const)() const |


## Member Function Documentation

#### [virtual] ~BitArchiveItem()
BitArchiveItem destructor.

<br/>

#### uint32_t index() const
Returns the index of the item in the archive. 

<br/>

#### bool isDir() const
Returns true if and only if the item is a directory (i.e. it has the property BitProperty::IsDir). 

<br/>

#### wstring name() const
Returns the name of the item, if available or inferable from the path, or an empty string otherwise. 

<br/>

#### wstring extension() const
Returns the extension of the item, if available or inferable from the name, or an empty string otherwise (e.g. when the item is a folder). 

<br/>

#### wstring path() const
Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise. 

<br/>

#### uint64_t size() const
Returns the uncompressed size of the item. 

<br/>

#### uint64_t packSize() const
Returns the compressed size of the item. 

<br/>

#### bool isEncrypted() const
Returns true if and only if the item is encrypted. 

<br/>

#### [BitPropVariant](./BitPropVariant) getProperty( [BitProperty](./bit7z) property ) const
Gets the specified item property.

Returns the value of the item property, if available, or an empty BitPropVariant. 

<br/>

#### map< [BitProperty](./bit7z), [BitPropVariant](./BitPropVariant) > itemProperties() const
Returns a map of all the available (i.e. non empty) item properties and their respective values. 

<br/>

