The [BitArchiveItemInfo](./BitArchiveItemInfo) class represents an archived item and that stores all its properties for later use.

```cpp
#include <bit7z/bitarchiveiteminfo.hpp>
```

_inherits from **[BitArchiveItem](./BitArchiveItem)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [attributes](#virtual-stduint32_t-attributes-const-final)() const final |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [crc](#stduint32_t-crc-const)() const |
| time_type | [creationTime](#time_type-creationtime-const)() const |
| tstring | [extension](#tstring-extension-const)() const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [index](#stduint32_t-index-const-noexcept)() const noexcept |
| bool | [isDir](#virtual-bool-isdir-const-final)() const final |
| bool | [isEncrypted](#bool-isencrypted-const)() const |
| bool | [isSymLink](#virtual-bool-issymlink-const-final)() const final |
| const [std::map](https://en.cppreference.com/w/cpp/container/map)< BitProperty, BitPropVariant > & | [itemProperties](#const-stdmap-bitproperty-bitpropvariant---itemproperties-const)() const |
| BitPropVariant | [itemProperty](#virtual-bitpropvariant-itemproperty-bitproperty-property--const-override)( BitProperty property ) const override |
| time_type | [lastAccessTime](#time_type-lastaccesstime-const)() const |
| time_type | [lastWriteTime](#time_type-lastwritetime-const)() const |
| tstring | [name](#virtual-tstring-name-const-final)() const final |
| native_string | [nativeName](#native_string-nativename-const)() const |
| native_string | [nativePath](#native_string-nativepath-const)() const |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [packSize](#stduint64_t-packsize-const)() const |
| tstring | [path](#virtual-tstring-path-const-final)() const final |
| sevenzip_string | [rawPath](#sevenzip_string-rawpath-const)() const |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [size](#virtual-stduint64_t-size-const-final)() const final |

## Member Function Documentation

### [virtual] [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) attributes() const final

Returns the item attributes.

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) crc() const

Returns the CRC value of the item.

---

### [time_type](./bit7z#typedef-time_type) creationTime() const

Returns the item creation time.

---

### [tstring](./bit7z#typedef-tstring) extension() const

Returns the extension of the item, if available or if it can be inferred from the name; otherwise it returns an empty string (e.g., when the item is a folder).

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) index() const noexcept

Returns the index of the item in the archive.

---

### [virtual] bool isDir() const final

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).

---

### bool isEncrypted() const

Returns true if and only if the item is encrypted.

---

### [virtual] bool isSymLink() const final

Returns true if and only if the item is a symbolic link (either has a non-empty BitProperty::SymLink, or it has POSIX/Win32 symbolic link file attributes).

---

### const [std::map](https://en.cppreference.com/w/cpp/container/map)< [BitProperty](./bit7z#enum-class-BitProperty), [BitPropVariant](./BitPropVariant) > & itemProperties() const

Returns a map of all the available (i.e., non-empty) item properties and their respective values.

---

### [virtual] [BitPropVariant](./BitPropVariant) itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const override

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

### [virtual] [tstring](./bit7z#typedef-tstring) name() const final

Returns the item's name; if not available, it tries to get it from the element's path or, if not possible, it returns an empty string.

---

### [native_string](./bit7z#typedef-native_string) nativeName() const

> [!NOTE]
> Same as name(), but returning a native string (i.e., [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string) on Windows, [std::string](https://en.cppreference.com/w/cpp/string/basic_string) elsewhere).

Returns the name of the item in the archive, if available or inferable from the path, or an empty string otherwise.

---

### [native_string](./bit7z#typedef-native_string) nativePath() const

> [!NOTE]
> Same as path(), but returning a native string (i.e., [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string) on Windows, [std::string](https://en.cppreference.com/w/cpp/string/basic_string) elsewhere).

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) packSize() const

Returns the compressed size of the item.

---

### [virtual] [tstring](./bit7z#typedef-tstring) path() const final

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.

---

### [sevenzip_string](./bit7z#typedef-sevenzip_string) rawPath() const

> [!NOTE]
> Same as path(), but returning a wide string (the internal string type used by 7-Zip on all OSes).

Returns the path of the item in the archive, if available or inferable from the name, or an empty string otherwise.

---

### [virtual] [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) size() const final

Returns the uncompressed size of the item.

---
