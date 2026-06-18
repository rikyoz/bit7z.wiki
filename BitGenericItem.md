The [BitGenericItem](./BitGenericItem) interface class represents a generic item (either inside or outside an archive).

```cpp
#include <bit7z/bitgenericitem.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [attributes](#pure-virtual-stduint32_t-attributes-const--0)() const = 0 |
| bool | [isDir](#pure-virtual-bool-isdir-const--0)() const = 0 |
| bool | [isSymLink](#pure-virtual-bool-issymlink-const--0)() const = 0 |
| BitPropVariant | [itemProperty](#pure-virtual-bitpropvariant-itemproperty-bitproperty-property--const--0)( BitProperty property ) const = 0 |
| tstring | [name](#pure-virtual-tstring-name-const--0)() const = 0 |
| tstring | [path](#pure-virtual-tstring-path-const--0)() const = 0 |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [size](#pure-virtual-stduint64_t-size-const--0)() const = 0 |

## Member Function Documentation

### [pure virtual] [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) attributes() const = 0

Returns the item attributes.

---

### [pure virtual] bool isDir() const = 0

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).

---

### [pure virtual] bool isSymLink() const = 0

Returns true if and only if the item is a symbolic link.

---

### [pure virtual] [BitPropVariant](./BitPropVariant) itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const = 0

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.

---

### [pure virtual] [tstring](./bit7z#typedef-tstring) name() const = 0

Returns the name of the item, if available or inferable from the path, or an empty string otherwise.

---

### [pure virtual] [tstring](./bit7z#typedef-tstring) path() const = 0

Returns the path of the item.

---

### [pure virtual] [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) size() const = 0

Returns the uncompressed size of the item.

---
