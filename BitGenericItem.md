The [BitGenericItem](./BitGenericItem) interface class represents a generic item (either inside or outside an archive).

```cpp
#include <bit7z/bitgenericitem.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| bool | [isDir](#pure-virtual-bool-isdir-const--0)() const = 0 |
| uint64_t | [size](#pure-virtual-uint64_t-size-const--0)() const = 0 |
| tstring | [name](#pure-virtual-tstring-name-const--0)() const = 0 |
| tstring | [path](#pure-virtual-tstring-path-const--0)() const = 0 |
| uint32_t | [attributes](#pure-virtual-uint32_t-attributes-const--0)() const = 0 |
| BitPropVariant | [itemProperty](#pure-virtual-bitpropvariant-itemproperty-bitproperty-property--const--0)( BitProperty property ) const = 0 |

## Member Function Documentation

### [pure virtual] bool isDir() const = 0

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).<br/>

### [pure virtual] uint64_t size() const = 0

Returns the uncompressed size of the item.<br/>

### [pure virtual] [tstring](./bit7z) name() const = 0

Returns the name of the item, if available or inferable from the path, or an empty string otherwise.<br/>

### [pure virtual] [tstring](./bit7z) path() const = 0

Returns the path of the item.<br/>

### [pure virtual] uint32_t attributes() const = 0

Returns the item attributes.<br/>

### [pure virtual] [BitPropVariant](./BitPropVariant) itemProperty( [BitProperty](./bit7z) property ) const = 0

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.<br/>
