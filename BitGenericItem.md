The [BitGenericItem](./BitGenericItem) interface class represents a generic item (either inside or outside an archive).

```cpp
#include <bit7z/bitgenericitem.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| uint32_t=0 | [attributes](#pure-virtual-uint32_t0-attributes-const)() const |
| bool=0 | [isDir](#pure-virtual-bool0-isdir-const)() const |
| bool=0 | [isSymLink](#pure-virtual-bool0-issymlink-const)() const |
| BitPropVariant=0 | [itemProperty](#pure-virtual-bitpropvariant0-itemproperty-bitproperty-property--const)( BitProperty property ) const |
| tstring=0 | [name](#pure-virtual-tstring0-name-const)() const |
| tstring=0 | [path](#pure-virtual-tstring0-path-const)() const |
| uint64_t=0 | [size](#pure-virtual-uint64_t0-size-const)() const |

## Member Function Documentation

### [pure virtual] uint32_t=0 attributes() const

Returns the item attributes.

---

### [pure virtual] bool=0 isDir() const

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).

---

### [pure virtual] bool=0 isSymLink() const

Returns true if and only if the item is a symbolic link.

---

### [pure virtual] [BitPropVariant](./BitPropVariant)=0 itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.

---

### [pure virtual] [tstring](./bit7z#typedef-tstring)=0 name() const

Returns the name of the item, if available or inferable from the path, or an empty string otherwise.

---

### [pure virtual] [tstring](./bit7z#typedef-tstring)=0 path() const

Returns the path of the item.

---

### [pure virtual] uint64_t=0 size() const

Returns the uncompressed size of the item.

---
