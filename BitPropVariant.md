The [BitPropVariant](./BitPropVariant) struct is a light extension to the WinAPI PROPVARIANT struct providing useful getters.

```cpp
#include <bit7z/bitpropvariant.hpp>
```

_inherits from **PROPVARIANT**_.

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [BitPropVariant](#bitpropvariant)() |
|  | [BitPropVariant](#bitpropvariant-bitpropvariant-other--noexcept)( BitPropVariant&& other ) noexcept |
|  | [BitPropVariant](#bitpropvariant-bool-value--noexcept)( bool value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-const-bitpropvariant-other-)( const BitPropVariant& other ) |
|  | [BitPropVariant](#bitpropvariant-const-stdwstring-value-)( const std::wstring& value ) |
|  | [BitPropVariant](#bitpropvariant-const-wchar_t-value-)( const wchar_t* value ) |
|  | [BitPropVariant](#bitpropvariant-filetime-value--noexcept)( FILETIME value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int16_t-value--noexcept)( int16_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int32_t-value--noexcept)( int32_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int64_t-value--noexcept)( int64_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int8_t-value--noexcept)( int8_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint16_t-value--noexcept)( uint16_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint32_t-value--noexcept)( uint32_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint64_t-value--noexcept)( uint64_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint8_t-value--noexcept)( uint8_t value ) noexcept |
|  | [~BitPropVariant](#bitpropvariant)() |
| void | [clear](#void-clear-noexcept)() noexcept |
| bool | [getBool](#bool-getbool-const)() const |
| FILETIME | [getFileTime](#filetime-getfiletime-const)() const |
| int16_t | [getInt16](#int16_t-getint16-const)() const |
| int32_t | [getInt32](#int32_t-getint32-const)() const |
| int64_t | [getInt64](#int64_t-getint64-const)() const |
| int8_t | [getInt8](#int8_t-getint8-const)() const |
| native_string | [getNativeString](#native_string-getnativestring-const)() const |
| tstring | [getString](#tstring-getstring-const)() const |
| time_type | [getTimePoint](#time_type-gettimepoint-const)() const |
| uint16_t | [getUInt16](#uint16_t-getuint16-const)() const |
| uint32_t | [getUInt32](#uint32_t-getuint32-const)() const |
| uint64_t | [getUInt64](#uint64_t-getuint64-const)() const |
| uint8_t | [getUInt8](#uint8_t-getuint8-const)() const |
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

### BitPropVariant()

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

### BitPropVariant( const [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string)& value )

Constructs a string BitPropVariant from a wstring.

_Parameters_:

- **value**: the wstring value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( const wchar_t* value )

Constructs a string BitPropVariant from a null-terminated C wide string.

_Parameters_:

- **value**: the null-terminated C wide string value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( FILETIME value ) noexcept

Constructs a FILETIME BitPropVariant.

_Parameters_:

- **value**: the FILETIME value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( int16_t value ) noexcept

Constructs a 16-bit integer BitPropVariant.

_Parameters_:

- **value**: the int16_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( int32_t value ) noexcept

Constructs a 32-bit integer BitPropVariant.

_Parameters_:

- **value**: the int32_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( int64_t value ) noexcept

Constructs a 64-bit integer BitPropVariant.

_Parameters_:

- **value**: the int64_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( int8_t value ) noexcept

Constructs an 8-bit integer BitPropVariant.

_Parameters_:

- **value**: the int8_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( uint16_t value ) noexcept

Constructs a 16-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint16_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( uint32_t value ) noexcept

Constructs a 32-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint32_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( uint64_t value ) noexcept

Constructs a 64-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint64_t value of the [BitPropVariant](./BitPropVariant)

---

### BitPropVariant( uint8_t value ) noexcept

Constructs an 8-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint8_t value of the [BitPropVariant](./BitPropVariant)

---

### ~BitPropVariant()

BitPropVariant destructor.

> [!NOTE]
> This is not virtual to maintain the same memory layout of the base struct!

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

### int16_t getInt16() const

Returns the 16-bit integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit integer).

---

### int32_t getInt32() const

Returns the 32-bit integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit integer).

---

### int64_t getInt64() const

Returns the 64-bit integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit integer).

---

### int8_t getInt8() const

Returns the 8-bit integer value of this variant (it throws an exception if the variant is not an 8-bit integer).

---

### [native_string](./bit7z#typedef-native_string) getNativeString() const

Returns the native string value of this variant (it throws an exception if the variant is not a string).

---

### [tstring](./bit7z#typedef-tstring) getString() const

Returns the string value of this variant (it throws an exception if the variant is not a string).

---

### [time_type](./bit7z#typedef-time_type) getTimePoint() const

Returns the FILETIME value of this variant converted to std::time_point (it throws an exception if the variant is not a filetime).

---

### uint16_t getUInt16() const

Returns the 16-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit unsigned integer).

---

### uint32_t getUInt32() const

Returns the 32-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit unsigned integer).

---

### uint64_t getUInt64() const

Returns the 64-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit unsigned integer).

---

### uint8_t getUInt8() const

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
> this will work only for T types for which a BitPropVariant constructor is defined!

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
