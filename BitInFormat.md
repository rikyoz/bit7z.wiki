The [BitInFormat](./BitInFormat) class specifies an extractable archive format.
> [!NOTE]
> Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace.

```cpp
#include <bit7z/bitformat.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| constexpr | [BitInFormat](#constexpr-bitinformat-unsigned-char-value--noexcept)( unsigned char value ) noexcept |
| bool | [operator!=](#bool-operator-bitinformat-const-other--const-noexcept)( BitInFormat const& other ) const noexcept |
| bool | [operator==](#bool-operator-bitinformat-const-other--const-noexcept)( BitInFormat const& other ) const noexcept |
| unsigned char | [value](#unsigned-char-value-const-noexcept)() const noexcept |

## Member Function Documentation

### constexpr BitInFormat( unsigned char value ) noexcept

Constructs a BitInFormat object with the ID value used by the 7z SDK.

_Parameters_:

- **value**: the value of the format in the 7z SDK.

---

### bool operator!=( [BitInFormat](./BitInFormat) const& other ) const noexcept

_Parameters_:

- **other**: the target object to compare to.

Returns a boolean value indicating whether this format is different from the "other" or not.

---

### bool operator==( [BitInFormat](./BitInFormat) const& other ) const noexcept

_Parameters_:

- **other**: the target object to compare to.

Returns a boolean value indicating whether this format is equal to the "other" or not.

---

### unsigned char value() const noexcept

Returns the value of the format in the 7z SDK.

---
