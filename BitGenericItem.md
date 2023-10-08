The [BitGenericItem](./BitGenericItem) interface class represents a generic item (either inside or outside an archive).

```cpp
#include <bit7z/bitgenericitem.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| uint32_t=0 | [attributes](#pure-virtual-auto-attributes-const---uint32_t--0)() const |
| bool=0 | [isDir](#pure-virtual-auto-isdir-const---bool--0)() const |
| bool=0 | [isSymLink](#pure-virtual-auto-issymlink-const---bool--0)() const |
| BitPropVariant=0 | [itemProperty](#pure-virtual-auto-itemproperty-bitproperty-property--const---bitpropvariant--0)( BitProperty property ) const |
| tstring=0 | [name](#pure-virtual-auto-name-const---tstring--0)() const |
| tstring=0 | [path](#pure-virtual-auto-path-const---tstring--0)() const |
| uint64_t=0 | [size](#pure-virtual-auto-size-const---uint64_t--0)() const |

## Member Function Documentation

### [pure virtual] auto attributes() const -> uint32_t = 0

Returns the item attributes.<br/>

### [pure virtual] auto isDir() const -> bool = 0

Returns true if and only if the item is a directory (i.e., it has the property BitProperty::IsDir).<br/>

### [pure virtual] auto isSymLink() const -> bool = 0

Returns true if and only if the item is a symbolic link.<br/>

### [pure virtual] auto itemProperty( [BitProperty](./bit7z#enum-class-BitProperty) property ) const -> [BitPropVariant](./BitPropVariant) = 0

Gets the specified item property.

_Parameters_:

- **property**: the property to be retrieved.

Returns the value of the item property, if available, or an empty BitPropVariant.<br/>

### [pure virtual] auto name() const -> [tstring](./bit7z#typedef-tstring) = 0

Returns the name of the item, if available or inferable from the path, or an empty string otherwise.<br/>

### [pure virtual] auto path() const -> [tstring](./bit7z#typedef-tstring) = 0

Returns the path of the item.<br/>

### [pure virtual] auto size() const -> uint64_t = 0

Returns the uncompressed size of the item.<br/>
