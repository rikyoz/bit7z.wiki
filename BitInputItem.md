A generic input item for compression operations.

```cpp
#include <bit7z/bitinputitem.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [attributes](#stduint32_t-attributes-const-noexcept)() const noexcept |
| bool | [hasNewData](#bool-hasnewdata-const-noexcept)() const noexcept |
| const sevenzip_string & | [inArchivePath](#const-sevenzip_string--inarchivepath-const)() const |
| bool | [isDir](#bool-isdir-const-noexcept)() const noexcept |
| bool | [isSymLink](#bool-issymlink-const-noexcept)() const noexcept |
| BitPropVariant | [itemProperty](#bitpropvariant-itemproperty-bitproperty-property--const)( BitProperty property ) const |
| const native_string & | [path](#const-native_string--path-const)() const |
| void | [setCreationTime](#void-setcreationtime-time_type-creationtime--noexcept)( time_type creationTime ) noexcept |
| void | [setLastAccessTime](#void-setlastaccesstime-time_type-lastaccesstime--noexcept)( time_type lastAccessTime ) noexcept |
| void | [setLastWriteTime](#void-setlastwritetime-time_type-lastwritetime--noexcept)( time_type lastWriteTime ) noexcept |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [size](#stduint64_t-size-const-noexcept)() const noexcept |

## Member Function Documentation

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) attributes() const noexcept

Returns the filesystem attributes of the item.

---

### bool hasNewData() const noexcept

Returns true if the item contributes new data to the archive (i.e., it is not merely a renamed entry from an existing archive).

---

### const [sevenzip_string](./bit7z#typedef-sevenzip_string) & inArchivePath() const

Returns the path of the item as it will be stored inside the archive.

---

### bool isDir() const noexcept

Returns true if the item represents a directory.

---

### bool isSymLink() const noexcept

Returns true if the item represents a symbolic link.

---

### [BitPropVariant](./BitPropVariant) itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const

_Parameters_:

- **property**: the property to retrieve.

Returns the value of the given property for this item.

---

### const [native_string](./bit7z#typedef-native_string) & path() const

Returns the native filesystem path of the item.

---

### void setCreationTime( [time_type](./bit7z#typedef-time_type) creationTime ) noexcept

Sets the creation time of the item.

_Parameters_:

- **creationTime**: the creation time to set.

---

### void setLastAccessTime( [time_type](./bit7z#typedef-time_type) lastAccessTime ) noexcept

Sets the last access time of the item.

_Parameters_:

- **lastAccessTime**: the last access time to set.

---

### void setLastWriteTime( [time_type](./bit7z#typedef-time_type) lastWriteTime ) noexcept

Sets the last write time of the item.

_Parameters_:

- **lastWriteTime**: the last write time to set.

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) size() const noexcept

Returns the uncompressed size of the item, in bytes.

---
