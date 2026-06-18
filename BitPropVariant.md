The [BitPropVariant](./BitPropVariant) struct is a light extension to the WinAPI PROPVARIANT struct providing useful getters.

```cpp
#include <bit7z/bitpropvariant.hpp>
```

_inherits from **PROPVARIANT**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitPropVariant](#bitpropvariant-noexcept)() noexcept |
|  | [BitPropVariant](#bitpropvariant-bitpropvariant-other--noexcept)( BitPropVariant&& other ) noexcept |
|  | [BitPropVariant](#bitpropvariant-bool-value--noexcept)( bool value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-const-bitpropvariant-other-)( const BitPropVariant& other ) |
|  | [BitPropVariant](#bitpropvariant-const-sevenzip_string-value-)( const sevenzip_string& value ) |
|  | [BitPropVariant](#bitpropvariant-const-sevenzip_stringvalue_type-value-)( const sevenzip_string::value_type* value ) |
|  | [BitPropVariant](#bitpropvariant-filetime-value--noexcept)( FILETIME value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stdint16_t-value--noexcept)( std::int16_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stdint32_t-value--noexcept)( std::int32_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stdint64_t-value--noexcept)( std::int64_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stdint8_t-value--noexcept)( std::int8_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stduint16_t-value--noexcept)( std::uint16_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stduint32_t-value--noexcept)( std::uint32_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stduint64_t-value--noexcept)( std::uint64_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-stduint8_t-value--noexcept)( std::uint8_t value ) noexcept |
|  | [~BitPropVariant](#bitpropvariant)() |
| void | [clear](#void-clear-noexcept)() noexcept |
| bool | [getBool](#bool-getbool-const)() const |
| FILETIME | [getFileTime](#filetime-getfiletime-const)() const |
| [std::int16_t](https://en.cppreference.com/w/cpp/types/integer) | [getInt16](#stdint16_t-getint16-const)() const |
| [std::int32_t](https://en.cppreference.com/w/cpp/types/integer) | [getInt32](#stdint32_t-getint32-const)() const |
| [std::int64_t](https://en.cppreference.com/w/cpp/types/integer) | [getInt64](#stdint64_t-getint64-const)() const |
| [std::int8_t](https://en.cppreference.com/w/cpp/types/integer) | [getInt8](#stdint8_t-getint8-const)() const |
| native_string | [getNativeString](#native_string-getnativestring-const)() const |
| sevenzip_string | [getRawString](#sevenzip_string-getrawstring-const)() const |
| tstring | [getString](#tstring-getstring-const)() const |
| time_type | [getTimePoint](#time_type-gettimepoint-const)() const |
| [std::uint16_t](https://en.cppreference.com/w/cpp/types/integer) | [getUInt16](#stduint16_t-getuint16-const)() const |
| [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) | [getUInt32](#stduint32_t-getuint32-const)() const |
| [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) | [getUInt64](#stduint64_t-getuint64-const)() const |
| [std::uint8_t](https://en.cppreference.com/w/cpp/types/integer) | [getUInt8](#stduint8_t-getuint8-const)() const |
| bool | [isBool](#bool-isbool-const-noexcept)() const noexcept |
| bool | [isEmpty](#bool-isempty-const-noexcept)() const noexcept |
| bool | [isFileTime](#bool-isfiletime-const-noexcept)() const noexcept |
| bool | [isInt16](#bool-isint16-const-noexcept)() const noexcept |
| bool | [isInt32](#bool-isint32-const-noexcept)() const noexcept |
| bool | [isInt64](#bool-isint64-const-noexcept)() const noexcept |
| bool | [isInt8](#bool-isint8-const-noexcept)() const noexcept |
| bool | [isString](#bool-isstring-const-noexcept)() const noexcept |
| bool | [isUInt16](#bool-isuint16-const-noexcept)() const noexcept |
| bool | [isUInt32](#bool-isuint32-const-noexcept)() const noexcept |
| bool | [isUInt64](#bool-isuint64-const-noexcept)() const noexcept |
| bool | [isUInt8](#bool-isuint8-const-noexcept)() const noexcept |
| BitPropVariant & | [operator=](#bitpropvariant--operator-bitpropvariant-other--noexcept)( BitPropVariant&& other ) noexcept |
| BitPropVariant & | [operator=](#bitpropvariant--operator-const-bitpropvariant-other-)( const BitPropVariant& other ) |
| BitPropVariant & | [operator=](#bitpropvariant--operator-const-t-value-)( const T& value ) |
| tstring | [toString](#tstring-tostring-const)() const |
| BitPropVariantType | [type](#bitpropvarianttype-type-const)() const |

## Member Function Documentation

### BitPropVariant() noexcept

Constructs an empty BitPropVariant object.

---

### BitPropVariant( [BitPropVariant](./BitPropVariant)&& other ) noexcept

Move constructs this BitPropVariant from another one.

_Parameters_:

- **other**: the variant to be moved.

---

### BitPropVariant( bool value ) noexcept

Constructs a boolean BitPropVariant.

_Parameters_:

- **value**: the bool value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( const [BitPropVariant](./BitPropVariant)& other )

Copy constructs this BitPropVariant from another one.

_Parameters_:

- **other**: the variant to be copied.

---

### BitPropVariant( const [sevenzip_string](./bit7z#typedef-sevenzip_string)& value )

Constructs a string BitPropVariant from a sevenzip_string.

_Parameters_:

- **value**: the [sevenzip_string](./bit7z#typedef-sevenzip_string) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( const [sevenzip_string](./bit7z#typedef-sevenzip_string)::value_type* value )

Constructs a string BitPropVariant from a null-terminated C wide string.

_Parameters_:

- **value**: the null-terminated C wide string value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( FILETIME value ) noexcept

Constructs a FILETIME BitPropVariant.

_Parameters_:

- **value**: the FILETIME value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::int16_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs a 16-bit integer BitPropVariant.

_Parameters_:

- **value**: the [std::int16_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::int32_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs a 32-bit integer BitPropVariant.

_Parameters_:

- **value**: the [std::int32_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::int64_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs a 64-bit integer BitPropVariant.

_Parameters_:

- **value**: the [std::int64_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::int8_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs an 8-bit integer BitPropVariant.

_Parameters_:

- **value**: the [std::int8_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::uint16_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs a 16-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the [std::uint16_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs a 32-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs a 64-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( [std::uint8_t](https://en.cppreference.com/w/cpp/types/integer) value ) noexcept

Constructs an 8-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the [std::uint8_t](https://en.cppreference.com/w/cpp/types/integer) value of the [BitPropVariant](./BitPropVariant)

---

### ~BitPropVariant()

BitPropVariant destructor.

> [!NOTE]
> This is not virtual to maintain the same memory layout of the base struct.

---

### void clear() noexcept

Clears the current value of the variant object.

---

### bool getBool() const

Returns the boolean value of this variant (it throws an exception if the variant is not a boolean value).

---

### FILETIME getFileTime() const

Returns the FILETIME value of this variant (it throws an exception if the variant is not a filetime).

---

### [std::int16_t](https://en.cppreference.com/w/cpp/types/integer) getInt16() const

Returns the 16-bit integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit integer).

---

### [std::int32_t](https://en.cppreference.com/w/cpp/types/integer) getInt32() const

Returns the 32-bit integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit integer).

---

### [std::int64_t](https://en.cppreference.com/w/cpp/types/integer) getInt64() const

Returns the 64-bit integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit integer).

---

### [std::int8_t](https://en.cppreference.com/w/cpp/types/integer) getInt8() const

Returns the 8-bit integer value of this variant (it throws an exception if the variant is not an 8-bit integer).

---

### [native_string](./bit7z#typedef-native_string) getNativeString() const

Returns the native string value of this variant (it throws an exception if the variant is not a string).

---

### [sevenzip_string](./bit7z#typedef-sevenzip_string) getRawString() const

Returns the raw string value of this variant (it throws an exception if the variant is not a string).

---

### [tstring](./bit7z#typedef-tstring) getString() const

Returns the string value of this variant (it throws an exception if the variant is not a string).

---

### [time_type](./bit7z#typedef-time_type) getTimePoint() const

Returns the FILETIME value of this variant converted to std::time_point (it throws an exception if the variant is not a filetime).

---

### [std::uint16_t](https://en.cppreference.com/w/cpp/types/integer) getUInt16() const

Returns the 16-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit unsigned integer).

---

### [std::uint32_t](https://en.cppreference.com/w/cpp/types/integer) getUInt32() const

Returns the 32-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit unsigned integer).

---

### [std::uint64_t](https://en.cppreference.com/w/cpp/types/integer) getUInt64() const

Returns the 64-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit unsigned integer).

---

### [std::uint8_t](https://en.cppreference.com/w/cpp/types/integer) getUInt8() const

Returns the 8-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8-bit unsigned integer).

---

### bool isBool() const noexcept

Returns a boolean value indicating whether the variant is a boolean value.

---

### bool isEmpty() const noexcept

Returns a boolean value indicating whether the variant is empty.

---

### bool isFileTime() const noexcept

Returns a boolean value indicating whether the variant is a FILETIME structure.

---

### bool isInt16() const noexcept

Returns a boolean value indicating whether the variant is an 8 or 16-bit integer.

---

### bool isInt32() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16 or 32-bit integer.

---

### bool isInt64() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16, 32 or 64-bit integer.

---

### bool isInt8() const noexcept

Returns a boolean value indicating whether the variant is an 8-bit integer.

---

### bool isString() const noexcept

Returns a boolean value indicating whether the variant is a string.

---

### bool isUInt16() const noexcept

Returns a boolean value indicating whether the variant is an 8 or 16-bit unsigned integer.

---

### bool isUInt32() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16 or 32-bit unsigned integer.

---

### bool isUInt64() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16, 32 or 64-bit unsigned integer.

---

### bool isUInt8() const noexcept

Returns a boolean value indicating whether the variant is an 8-bit unsigned integer.

---

### [BitPropVariant](./BitPropVariant) & operator=( [BitPropVariant](./BitPropVariant)&& other ) noexcept

Move assignment operator.

_Parameters_:

- **other**: the variant to be moved.

Returns a reference to *this object (with the moved values from other).

---

### [BitPropVariant](./BitPropVariant) & operator=( const [BitPropVariant](./BitPropVariant)& other )

Copy assignment operator.

_Parameters_:

- **other**: the variant to be copied.

Returns a reference to *this object (with the copied values from other).

---

### [BitPropVariant](./BitPropVariant) & operator=( const T& value )

Assignment operator.

> [!NOTE]
> this will work only for T types for which a BitPropVariant constructor is defined.

_Parameters_:

- **value**: the value to be assigned to the object

Returns a reference to *this object having the value as new variant value

---

### [tstring](./bit7z#typedef-tstring) toString() const

Returns the value of this variant converted from any supported type to [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string).

---

### [BitPropVariantType](./bit7z#enum-class-BitPropVariantType) type() const

Returns the BitPropVariantType of this variant.

---
