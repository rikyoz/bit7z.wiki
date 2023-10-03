The [BitInFormat](./BitInFormat) class specifies an extractable archive format.
> 🛈 **Note:** Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace.

```cpp
#include <bit7z/bitformat.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| constexpr | [BitInFormat](#constexpr-bitinformat-unsigned-char-value--noexcept)( unsigned char value ) noexcept |
| bool | [operator!=](#auto-operator-bitinformat-const-other--const-noexcept---bool)( BitInFormat const& other ) const noexcept |
| bool | [operator==](#auto-operator-bitinformat-const-other--const-noexcept---bool)( BitInFormat const& other ) const noexcept |
| unsigned char | [value](#auto-value-const-noexcept---unsigned-char)() const noexcept |

## Member Function Documentation

### constexpr BitInFormat( unsigned char value ) noexcept

Constructs a BitInFormat object with the ID value used by the 7z SDK.

_Parameters_:

- **value**: the value of the format in the 7z SDK.<br/>

### auto operator!=( [BitInFormat](./BitInFormat) const& other ) const noexcept -> bool

_Parameters_:

- **other**: the target object to compare to.

Returns a boolean value indicating whether this format is different from the "other" or not.<br/>

### auto operator==( [BitInFormat](./BitInFormat) const& other ) const noexcept -> bool

_Parameters_:

- **other**: the target object to compare to.

Returns a boolean value indicating whether this format is equal to the "other" or not.<br/>

### auto value() const noexcept -> unsigned char

Returns the value of the format in the 7z SDK.<br/>
