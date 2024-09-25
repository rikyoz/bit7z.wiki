The [BitInOutFormat](./BitInOutFormat) class specifies a format available for creating new archives and extract old ones.
> [!NOTE]
> Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace.

```cpp
#include <bit7z/bitformat.hpp>
```

_inherits from **[BitInFormat](./BitInFormat)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| constexpr | [BitInOutFormat](#constexpr-bitinoutformat-unsigned-char-value-const-tchar-ext-bitcompressionmethod-defaultmethod-formatfeatures-features--noexcept)( unsigned char value, const tchar* ext, BitCompressionMethod defaultMethod, FormatFeatures features ) noexcept |
| BitCompressionMethod | [defaultMethod](#bitcompressionmethod-defaultmethod-const-noexcept)() const noexcept |
| const tchar * | [extension](#const-tchar--extension-const-noexcept)() const noexcept |
| FormatFeatures | [features](#formatfeatures-features-const-noexcept)() const noexcept |
| bool | [hasFeature](#bool-hasfeature-formatfeatures-feature--const-noexcept)( FormatFeatures feature ) const noexcept |
| bool | [operator!=](#bool-operator-bitinformat-const-other--const-noexcept)( BitInFormat const& other ) const noexcept |
| bool | [operator==](#bool-operator-bitinformat-const-other--const-noexcept)( BitInFormat const& other ) const noexcept |
| unsigned char | [value](#unsigned-char-value-const-noexcept)() const noexcept |

## Member Function Documentation

### constexpr BitInOutFormat( unsigned char value, const [tchar](./bit7z#typedef-tchar)* ext, [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod) defaultMethod, [FormatFeatures](./bit7z#enum-class-FormatFeatures) features ) noexcept

Constructs a BitInOutFormat object with an ID value, an extension and a set of supported features.

_Parameters_:

- **value**: the value of the format in the 7z SDK.
- **ext**: the default file extension of the archive format.
- **defaultMethod**: the default method used for compressing the archive format.
- **features**: the set of features supported by the archive format

---

### [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod) defaultMethod() const noexcept

Returns the default method used for compressing the archive format.

---

### const [tchar](./bit7z#typedef-tchar) * extension() const noexcept

Returns the default file extension of the archive format.

---

### [FormatFeatures](./bit7z#enum-class-FormatFeatures) features() const noexcept

Returns the bitset of the features supported by the format.

---

### bool hasFeature( [FormatFeatures](./bit7z#enum-class-FormatFeatures) feature ) const noexcept

Checks if the format has a specific feature (see FormatFeatures enum).

_Parameters_:

- **feature**: feature to be checked.

Returns a boolean value indicating whether the format has the given feature.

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
