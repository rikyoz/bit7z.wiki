The [BitInOutFormat](./BitInOutFormat) class specifies a format available for creating new archives and extract old ones.
> 🛈 **Note:** Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace.

```cpp
#include <bit7z/bitformat.hpp>
```

_inherits from **[BitInFormat](./BitInFormat)**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
| constexpr | [BitInOutFormat](#constexpr-bitinoutformat-unsigned-char-value-const-tchar-ext-bitcompressionmethod-defaultmethod-formatfeatures-features--noexcept)( unsigned char value, const tchar* ext, BitCompressionMethod defaultMethod, FormatFeatures features ) noexcept |
| BitCompressionMethod | [defaultMethod](#auto-defaultmethod-const-noexcept---bitcompressionmethod)() const noexcept |
| const tchar * | [extension](#auto-extension-const-noexcept---const-tchar)() const noexcept |
| FormatFeatures | [features](#auto-features-const-noexcept---formatfeatures)() const noexcept |
| bool | [hasFeature](#auto-hasfeature-formatfeatures-feature--const-noexcept---bool)( FormatFeatures feature ) const noexcept |
| bool | [operator!=](#auto-operator-bitinformat-const-other--const-noexcept---bool)( BitInFormat const& other ) const noexcept |
| bool | [operator==](#auto-operator-bitinformat-const-other--const-noexcept---bool)( BitInFormat const& other ) const noexcept |
| unsigned char | [value](#auto-value-const-noexcept---unsigned-char)() const noexcept |

## Member Function Documentation

### constexpr BitInOutFormat( unsigned char value, const [tchar](./bit7z#typedef-tchar)* ext, [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod) defaultMethod, [FormatFeatures](./bit7z#enum-class-FormatFeatures) features ) noexcept

Constructs a BitInOutFormat object with an ID value, an extension and a set of supported features.

_Parameters_:

- **value**: the value of the format in the 7z SDK.
- **ext**: the default file extension of the archive format.
- **defaultMethod**: the default method used for compressing the archive format.
- **features**: the set of features supported by the archive format<br/>

### auto defaultMethod() const noexcept -> [BitCompressionMethod](./bit7z#enum-class-BitCompressionMethod)

Returns the default method used for compressing the archive format.<br/>

### auto extension() const noexcept -> const [tchar](./bit7z#typedef-tchar)*

Returns the default file extension of the archive format.<br/>

### auto features() const noexcept -> [FormatFeatures](./bit7z#enum-class-FormatFeatures)

Returns the bitset of the features supported by the format.<br/>

### auto hasFeature( [FormatFeatures](./bit7z#enum-class-FormatFeatures) feature ) const noexcept -> bool

Checks if the format has a specific feature (see FormatFeatures enum).

_Parameters_:

- **feature**: feature to be checked.

Returns a boolean value indicating whether the format has the given feature.<br/>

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
