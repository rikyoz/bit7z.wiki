The [BitArchiveItemInfo](./BitArchiveItemInfo) class represents an archived item and that stores all its properties for later use.

```cpp
#include <bit7z/bitarchiveiteminfo.hpp>
```

_inherits from **[BitArchiveItem](./BitArchiveItem)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| uint32_t override | [attributes](#virtual-auto-attributes-const---uint32_t-override)() const |
| uint32_t | [crc](#auto-crc-const---uint32_t)() const |
| time_type | [creationTime](#auto-creationtime-const---time_type)() const |
| tstring | [extension](#auto-extension-const---tstring)() const |
| uint32_t | [index](#auto-index-const-noexcept---uint32_t)() const noexcept |
| bool override | [isDir](#virtual-auto-isdir-const---bool-override)() const |
| bool | [isEncrypted](#auto-isencrypted-const---bool)() const |
| bool override | [isSymLink](#virtual-auto-issymlink-const---bool-override)() const |
| map< BitProperty, BitPropVariant > | [itemProperties](#auto-itemproperties-const---map-bitproperty-bitpropvariant-)() const |
| BitPropVariant override | [itemProperty](#virtual-auto-itemproperty-bitproperty-property--const---bitpropvariant-override)( BitProperty property ) const |
| time_type | [lastAccessTime](#auto-lastaccesstime-const---time_type)() const |
| time_type | [lastWriteTime](#auto-lastwritetime-const---time_type)() const |
| tstring override | [name](#virtual-auto-name-const---tstring-override)() const |
| native_string | [nativePath](#auto-nativepath-const---native_string)() const |
| uint64_t | [packSize](#auto-packsize-const---uint64_t)() const |
| tstring override | [path](#virtual-auto-path-const---tstring-override)() const |
| uint64_t override | [size](#virtual-auto-size-const---uint64_t-override)() const |

## Member Function Documentation

### [virtual] auto attributes() const -> uint32_t override

Returns the item attributes.<br/>

### auto crc() const -> uint32_t

Returns the CRC value of the item.<br/>

### auto creationTime() const -> [time_type](./bit7z#typedef-time_type)

Returns the item creation time.<br/>

### auto extension() const -> [tstring](./bit7z#typedef-tstring)

Returns the extension of the item, if available or if it can be inferred from the name; otherwise it returns an empty string (e.g., when the item is a folder).<br/>

### auto index() const noexcept -> uint32_t

Returns the index of the item in the archive.<br/>

### [virtual] auto isDir() const -> bool override

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).<br/>

### auto isEncrypted() const -> bool

Returns true if and only if the item is encrypted.<br/>

### [virtual] auto isSymLink() const -> bool override

Returns true if and only if the item is a symbolic link (either has a non-empty BitProperty::SymLink, or it has POSIX/Win32 symbolic link file attributes).<br/>

### auto itemProperties() const -> map< [BitProperty](./bit7z#enum-class-BitProperty), [BitPropVariant](./BitPropVariant) >

Returns a map of all the available (i.e., non-empty) item properties and their respective values.<br/>

### [virtual] auto itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const -> [BitPropVariant](./BitPropVariant) override

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.<br/>

### auto lastAccessTime() const -> [time_type](./bit7z#typedef-time_type)

Returns the item last access time.<br/>

### auto lastWriteTime() const -> [time_type](./bit7z#typedef-time_type)

Returns the item last write time.<br/>

### [virtual] auto name() const -> [tstring](./bit7z#typedef-tstring) override

Returns the item's name; if not available, it tries to get it from the element's path or, if not possible, it returns an empty string.<br/>

### auto nativePath() const -> [native_string](./bit7z#typedef-native_string)

> 🛈 **Note:** Same as path(), but returning a native string (i.e., [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string) on Windows, [std::string](https://en.cppreference.com/w/cpp/string/basic_string) elsewhere).

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.<br/>

### auto packSize() const -> uint64_t

Returns the compressed size of the item.<br/>

### [virtual] auto path() const -> [tstring](./bit7z#typedef-tstring) override

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.<br/>

### [virtual] auto size() const -> uint64_t override

Returns the uncompressed size of the item.<br/>
