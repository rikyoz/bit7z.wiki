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
| bool | [getBool](#auto-getbool-const---bool)() const |
| FILETIME | [getFileTime](#auto-getfiletime-const---filetime)() const |
| int16_t | [getInt16](#auto-getint16-const---int16_t)() const |
| int32_t | [getInt32](#auto-getint32-const---int32_t)() const |
| int64_t | [getInt64](#auto-getint64-const---int64_t)() const |
| int8_t | [getInt8](#auto-getint8-const---int8_t)() const |
| native_string | [getNativeString](#auto-getnativestring-const---native_string)() const |
| tstring | [getString](#auto-getstring-const---tstring)() const |
| time_type | [getTimePoint](#auto-gettimepoint-const---time_type)() const |
| uint16_t | [getUInt16](#auto-getuint16-const---uint16_t)() const |
| uint32_t | [getUInt32](#auto-getuint32-const---uint32_t)() const |
| uint64_t | [getUInt64](#auto-getuint64-const---uint64_t)() const |
| uint8_t | [getUInt8](#auto-getuint8-const---uint8_t)() const |
| bool | [isBool](#auto-isbool-const-noexcept---bool)() const noexcept |
| bool | [isEmpty](#auto-isempty-const-noexcept---bool)() const noexcept |
| bool | [isFileTime](#auto-isfiletime-const-noexcept---bool)() const noexcept |
| bool | [isInt16](#auto-isint16-const-noexcept---bool)() const noexcept |
| bool | [isInt32](#auto-isint32-const-noexcept---bool)() const noexcept |
| bool | [isInt64](#auto-isint64-const-noexcept---bool)() const noexcept |
| bool | [isInt8](#auto-isint8-const-noexcept---bool)() const noexcept |
| bool | [isString](#auto-isstring-const-noexcept---bool)() const noexcept |
| bool | [isUInt16](#auto-isuint16-const-noexcept---bool)() const noexcept |
| bool | [isUInt32](#auto-isuint32-const-noexcept---bool)() const noexcept |
| bool | [isUInt64](#auto-isuint64-const-noexcept---bool)() const noexcept |
| bool | [isUInt8](#auto-isuint8-const-noexcept---bool)() const noexcept |
| BitPropVariant & | [operator=](#auto-operator-bitpropvariant-other--noexcept---bitpropvariant)( BitPropVariant&& other ) noexcept |
| BitPropVariant & | [operator=](#auto-operator-const-bitpropvariant-other----bitpropvariant)( const BitPropVariant& other ) |
| BitPropVariant & | [operator=](#auto-operator-const-t-value----bitpropvariant)( const T& value ) noexcept( std::is_integral< T >::value ) |
| tstring | [toString](#auto-tostring-const---tstring)() const |
| BitPropVariantType | [type](#auto-type-const---bitpropvarianttype)() const |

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

### auto getBool() const -> bool

Returns the boolean value of this variant (it throws an exception if the variant is not a boolean value).

---

### auto getFileTime() const -> FILETIME

Returns the FILETIME value of this variant (it throws an exception if the variant is not a filetime).

---

### auto getInt16() const -> int16_t

Returns the 16-bit integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit integer).

---

### auto getInt32() const -> int32_t

Returns the 32-bit integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit integer).

---

### auto getInt64() const -> int64_t

Returns the 64-bit integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit integer).

---

### auto getInt8() const -> int8_t

Returns the 8-bit integer value of this variant (it throws an exception if the variant is not an 8-bit integer).

---

### auto getNativeString() const -> [native_string](./bit7z#typedef-native_string)

Returns the native string value of this variant (it throws an exception if the variant is not a string).

---

### auto getString() const -> [tstring](./bit7z#typedef-tstring)

Returns the string value of this variant (it throws an exception if the variant is not a string).

---

### auto getTimePoint() const -> [time_type](./bit7z#typedef-time_type)

Returns the FILETIME value of this variant converted to std::time_point (it throws an exception if the variant is not a filetime).

---

### auto getUInt16() const -> uint16_t

Returns the 16-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit unsigned integer).

---

### auto getUInt32() const -> uint32_t

Returns the 32-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit unsigned integer).

---

### auto getUInt64() const -> uint64_t

Returns the 64-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit unsigned integer).

---

### auto getUInt8() const -> uint8_t

Returns the 8-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8-bit unsigned integer).

---

### auto isBool() const noexcept -> bool

Returns a boolean value indicating whether the variant is a boolean value.

---

### auto isEmpty() const noexcept -> bool

Returns a boolean value indicating whether the variant is empty.

---

### auto isFileTime() const noexcept -> bool

Returns a boolean value indicating whether the variant is a FILETIME structure.

---

### auto isInt16() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8 or 16-bit integer.

---

### auto isInt32() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8, 16 or 32-bit integer.

---

### auto isInt64() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8, 16, 32 or 64-bit integer.

---

### auto isInt8() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8-bit integer.

---

### auto isString() const noexcept -> bool

Returns a boolean value indicating whether the variant is a string.

---

### auto isUInt16() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8 or 16-bit unsigned integer.

---

### auto isUInt32() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8, 16 or 32-bit unsigned integer.

---

### auto isUInt64() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8, 16, 32 or 64-bit unsigned integer.

---

### auto isUInt8() const noexcept -> bool

Returns a boolean value indicating whether the variant is an 8-bit unsigned integer.

---

### auto operator=( [BitPropVariant](./BitPropVariant)&& other ) noexcept -> [BitPropVariant](./BitPropVariant)&

Move assignment operator.

_Parameters_:

- **other**: the variant to be moved.

Returns a reference to *this object (with the moved values from other).

---

### auto operator=( const [BitPropVariant](./BitPropVariant)& other ) -> [BitPropVariant](./BitPropVariant)&

Copy assignment operator.

_Parameters_:

- **other**: the variant to be copied.

Returns a reference to *this object (with the copied values from other).

---

### auto operator=( const T& value ) -> [BitPropVariant](./BitPropVariant)&

Assignment operator.

> [!NOTE]
> this will work only for T types for which a BitPropVariant constructor is defined!

_Parameters_:

- **value**: the value to be assigned to the object

Returns a reference to *this object having the value as new variant value

---

### auto toString() const -> [tstring](./bit7z#typedef-tstring)

Returns the value of this variant converted from any supported type to [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string).

---

### auto type() const -> [BitPropVariantType](./bit7z#enum-class-BitPropVariantType)

Returns the BitPropVariantType of this variant.

---
