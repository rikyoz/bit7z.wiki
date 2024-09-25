The [BitArchiveItemInfo](./BitArchiveItemInfo) class represents an archived item and that stores all its properties for later use.

```cpp
#include <bit7z/bitarchiveiteminfo.hpp>
```

_inherits from **[BitArchiveItem](./BitArchiveItem)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| uint32_t override | [attributes](#virtual-uint32_t-override-attributes-const)() const |
| uint32_t | [crc](#uint32_t-crc-const)() const |
| time_type | [creationTime](#time_type-creationtime-const)() const |
| tstring | [extension](#tstring-extension-const)() const |
| uint32_t | [index](#uint32_t-index-const-noexcept)() const noexcept |
| bool override | [isDir](#virtual-bool-override-isdir-const)() const |
| bool | [isEncrypted](#bool-isencrypted-const)() const |
| bool override | [isSymLink](#virtual-bool-override-issymlink-const)() const |
| [map](https://en.cppreference.com/w/cpp/container/map)< BitProperty, BitPropVariant > | [itemProperties](#map-bitproperty-bitpropvariant--itemproperties-const)() const |
| BitPropVariant override | [itemProperty](#virtual-bitpropvariant-override-itemproperty-bitproperty-property--const)( BitProperty property ) const |
| time_type | [lastAccessTime](#time_type-lastaccesstime-const)() const |
| time_type | [lastWriteTime](#time_type-lastwritetime-const)() const |
| tstring override | [name](#virtual-tstring-override-name-const)() const |
| native_string | [nativePath](#native_string-nativepath-const)() const |
| uint64_t | [packSize](#uint64_t-packsize-const)() const |
| tstring override | [path](#virtual-tstring-override-path-const)() const |
| uint64_t override | [size](#virtual-uint64_t-override-size-const)() const |

## Member Function Documentation

### [virtual] uint32_t override attributes() const

Returns the item attributes.

---

### uint32_t crc() const

Returns the CRC value of the item.

---

### [time_type](./bit7z#typedef-time_type) creationTime() const

Returns the item creation time.

---

### [tstring](./bit7z#typedef-tstring) extension() const

Returns the extension of the item, if available or if it can be inferred from the name; otherwise it returns an empty string (e.g., when the item is a folder).

---

### uint32_t index() const noexcept

Returns the index of the item in the archive.

---

### [virtual] bool override isDir() const

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).

---

### bool isEncrypted() const

Returns true if and only if the item is encrypted.

---

### [virtual] bool override isSymLink() const

Returns true if and only if the item is a symbolic link (either has a non-empty BitProperty::SymLink, or it has POSIX/Win32 symbolic link file attributes).

---

### [map](https://en.cppreference.com/w/cpp/container/map)< [BitProperty](./bit7z#enum-class-BitProperty), [BitPropVariant](./BitPropVariant) > itemProperties() const

Returns a map of all the available (i.e., non-empty) item properties and their respective values.

---

### [virtual] [BitPropVariant](./BitPropVariant) override itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.

---

### [time_type](./bit7z#typedef-time_type) lastAccessTime() const

Returns the item last access time.

---

### [time_type](./bit7z#typedef-time_type) lastWriteTime() const

Returns the item last write time.

---

### [virtual] [tstring](./bit7z#typedef-tstring) override name() const

Returns the item's name; if not available, it tries to get it from the element's path or, if not possible, it returns an empty string.

---

### [native_string](./bit7z#typedef-native_string) nativePath() const

> [!NOTE]
> Same as path(), but returning a native string (i.e., [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string) on Windows, [std::string](https://en.cppreference.com/w/cpp/string/basic_string) elsewhere).

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.

---

### uint64_t packSize() const

Returns the compressed size of the item.

---

### [virtual] [tstring](./bit7z#typedef-tstring) override path() const

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.

---

### [virtual] uint64_t override size() const

Returns the uncompressed size of the item.

---
