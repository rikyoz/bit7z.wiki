The [BitArchiveItemInfo](./BitArchiveItemInfo) class represents an archived item and that stores all its properties for later use.

```cpp
#include <bit7z/bitarchiveiteminfo.hpp>
```

_inherits from **[BitArchiveItem](./BitArchiveItem)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| BitPropVariant | [itemProperty](#virtual-bitpropvariant-itemproperty-bitproperty-property--const-override)( BitProperty property ) const override |
| [map](https://en.cppreference.com/w/cpp/container/map)< BitProperty, BitPropVariant > | [itemProperties](#map-bitproperty-bitpropvariant--itemproperties-const)() const |
| uint32_t | [index](#uint32_t-index-const-noexcept)() const noexcept |
| bool | [isDir](#virtual-bool-isdir-const-override)() const override |
| tstring | [name](#virtual-tstring-name-const-override)() const override |
| tstring | [extension](#tstring-extension-const)() const |
| tstring | [path](#virtual-tstring-path-const-override)() const override |
| uint64_t | [size](#virtual-uint64_t-size-const-override)() const override |
| time_type | [creationTime](#time_type-creationtime-const)() const |
| time_type | [lastAccessTime](#time_type-lastaccesstime-const)() const |
| time_type | [lastWriteTime](#time_type-lastwritetime-const)() const |
| uint32_t | [attributes](#virtual-uint32_t-attributes-const-override)() const override |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |
| uint32_t | [crc](#uint32_t-crc-const)() const |
| bool | [isEncrypted](#bool-isencrypted-const)() const |

## Member Function Documentation

### [virtual] [BitPropVariant](./BitPropVariant) itemProperty( [BitProperty](./bit7z) property ) const override

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.<br/>

### [map](https://en.cppreference.com/w/cpp/container/map)< [BitProperty](./bit7z), [BitPropVariant](./BitPropVariant) > itemProperties() const

Returns a map of all the available (i.e., non-empty) item properties and their respective values.<br/>

### uint32_t index() const noexcept

Returns the index of the item in the archive.<br/>

### [virtual] bool isDir() const override

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).<br/>

### [virtual] [tstring](./bit7z) name() const override

Returns the item's name; if not available, it tries to get it from the element's path or, if not possible, it returns an empty string.<br/>

### [tstring](./bit7z) extension() const

Returns the extension of the item, if available or if it can be inferred from the name; otherwise it returns an empty string (e.g., when the item is a folder).<br/>

### [virtual] [tstring](./bit7z) path() const override

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.<br/>

### [virtual] uint64_t size() const override

Returns the uncompressed size of the item.<br/>

### [time_type](./bit7z) creationTime() const

Returns the item creation time.<br/>

### [time_type](./bit7z) lastAccessTime() const

Returns the item last access time.<br/>

### [time_type](./bit7z) lastWriteTime() const

Returns the item last write time.<br/>

### [virtual] uint32_t attributes() const override

Returns the item attributes.<br/>

### uint64_t packSize() const

Returns the compressed size of the item.<br/>

### uint32_t crc() const

Returns the CRC value of the item.<br/>

### bool isEncrypted() const

Returns true if and only if the item is encrypted.<br/>
