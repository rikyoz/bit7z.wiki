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
|  | [BitPropVariant](#bitpropvariant-const-bitpropvariant-other-)( const BitPropVariant& other ) |
|  | [BitPropVariant](#bitpropvariant-bitpropvariant-other--noexcept)( BitPropVariant&& other ) noexcept |
|  | [BitPropVariant](#bitpropvariant-bool-value--noexcept)( bool value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-const-wchar_t-value-)( const wchar_t* value ) |
|  | [BitPropVariant](#bitpropvariant-const-stdwstring-value-)( const std::wstring& value ) |
|  | [BitPropVariant](#bitpropvariant-uint8_t-value--noexcept)( uint8_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint16_t-value--noexcept)( uint16_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint32_t-value--noexcept)( uint32_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-uint64_t-value--noexcept)( uint64_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int8_t-value--noexcept)( int8_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int16_t-value--noexcept)( int16_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int32_t-value--noexcept)( int32_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-int64_t-value--noexcept)( int64_t value ) noexcept |
|  | [BitPropVariant](#bitpropvariant-const-filetime-value--noexcept)( const FILETIME& value ) noexcept |
|  | [~BitPropVariant](#bitpropvariant)() |
| BitPropVariant & | [operator=](#bitpropvariant--operator-const-bitpropvariant-other-)( const BitPropVariant& other ) |
| BitPropVariant & | [operator=](#bitpropvariant--operator-bitpropvariant-other--noexcept)( BitPropVariant&& other ) noexcept |
| BitPropVariant & | [operator=](#bitpropvariant--operator-const-t-value-)( const T& value ) noexcept( std::is_integral< T >::value ) |
| bool | [getBool](#bool-getbool-const)() const |
| tstring | [getString](#tstring-getstring-const)() const |
| uint8_t | [getUInt8](#uint8_t-getuint8-const)() const |
| uint16_t | [getUInt16](#uint16_t-getuint16-const)() const |
| uint32_t | [getUInt32](#uint32_t-getuint32-const)() const |
| uint64_t | [getUInt64](#uint64_t-getuint64-const)() const |
| int8_t | [getInt8](#int8_t-getint8-const)() const |
| int16_t | [getInt16](#int16_t-getint16-const)() const |
| int32_t | [getInt32](#int32_t-getint32-const)() const |
| int64_t | [getInt64](#int64_t-getint64-const)() const |
| FILETIME | [getFileTime](#filetime-getfiletime-const)() const |
| time_type | [getTimePoint](#time_type-gettimepoint-const)() const |
| tstring | [toString](#tstring-tostring-const)() const |
| bool | [isEmpty](#bool-isempty-const-noexcept)() const noexcept |
| bool | [isBool](#bool-isbool-const-noexcept)() const noexcept |
| bool | [isString](#bool-isstring-const-noexcept)() const noexcept |
| bool | [isUInt8](#bool-isuint8-const-noexcept)() const noexcept |
| bool | [isUInt16](#bool-isuint16-const-noexcept)() const noexcept |
| bool | [isUInt32](#bool-isuint32-const-noexcept)() const noexcept |
| bool | [isUInt64](#bool-isuint64-const-noexcept)() const noexcept |
| bool | [isInt8](#bool-isint8-const-noexcept)() const noexcept |
| bool | [isInt16](#bool-isint16-const-noexcept)() const noexcept |
| bool | [isInt32](#bool-isint32-const-noexcept)() const noexcept |
| bool | [isInt64](#bool-isint64-const-noexcept)() const noexcept |
| bool | [isFileTime](#bool-isfiletime-const-noexcept)() const noexcept |
| BitPropVariantType | [type](#bitpropvarianttype-type-const)() const |
| void | [clear](#void-clear-noexcept)() noexcept |

## Member Function Documentation

### BitPropVariant()

Constructs an empty BitPropVariant object.<br/>

### BitPropVariant( const [BitPropVariant](./BitPropVariant)& other )

Copy constructs this BitPropVariant from another one.

_Parameters_:

- **other**: the variant to be copied.<br/>

### BitPropVariant( [BitPropVariant](./BitPropVariant)&& other ) noexcept

Move constructs this BitPropVariant from another one.

_Parameters_:

- **other**: the variant to be moved.<br/>

### BitPropVariant( bool value ) noexcept

Constructs a boolean BitPropVariant.

_Parameters_:

- **value**: the bool value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( const wchar_t* value )

Constructs a string BitPropVariant from a null-terminated C wide string.

_Parameters_:

- **value**: the null-terminated C wide string value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( const [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string)& value )

Constructs a string BitPropVariant from a wstring.

_Parameters_:

- **value**: the wstring value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( uint8_t value ) noexcept

Constructs an 8-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint8_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( uint16_t value ) noexcept

Constructs a 16-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint16_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( uint32_t value ) noexcept

Constructs a 32-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint32_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( uint64_t value ) noexcept

Constructs a 64-bit unsigned integer BitPropVariant.

_Parameters_:

- **value**: the uint64_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( int8_t value ) noexcept

Constructs an 8-bit integer BitPropVariant.

_Parameters_:

- **value**: the int8_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( int16_t value ) noexcept

Constructs a 16-bit integer BitPropVariant.

_Parameters_:

- **value**: the int16_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( int32_t value ) noexcept

Constructs a 32-bit integer BitPropVariant.

_Parameters_:

- **value**: the int32_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( int64_t value ) noexcept

Constructs a 64-bit integer BitPropVariant.

_Parameters_:

- **value**: the int64_t value of the [BitPropVariant](./BitPropVariant)<br/>

### BitPropVariant( const FILETIME& value ) noexcept

Constructs a FILETIME BitPropVariant.

_Parameters_:

- **value**: the FILETIME value of the [BitPropVariant](./BitPropVariant)<br/>

### ~BitPropVariant()

BitPropVariant destructor.

**Note:** This is not virtual to maintain the same memory layout of the base struct!<br/>

### [BitPropVariant](./BitPropVariant) & operator=( const [BitPropVariant](./BitPropVariant)& other )

Copy assignment operator.

_Parameters_:

- **other**: the variant to be copied.

Returns a reference to *this object (with the copied values from other).<br/>

### [BitPropVariant](./BitPropVariant) & operator=( [BitPropVariant](./BitPropVariant)&& other ) noexcept

Move assignment operator.

_Parameters_:

- **other**: the variant to be moved.

Returns a reference to *this object (with the moved values from other).<br/>

### [BitPropVariant](./BitPropVariant) & operator=( const T& value )

Assignment operator.

**Note:** this will work only for T types for which a BitPropVariant constructor is defined!

_Parameters_:

- **value**: the value to be assigned to the object

Returns a reference to *this object having the value as new variant value<br/>

### bool getBool() const

Returns the boolean value of this variant (it throws an exception if the variant is not a boolean value).<br/>

### [tstring](./bit7z) getString() const

Returns the string value of this variant (it throws an exception if the variant is not a string).<br/>

### uint8_t getUInt8() const

Returns the 8-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8-bit unsigned integer).<br/>

### uint16_t getUInt16() const

Returns the 16-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit unsigned integer).<br/>

### uint32_t getUInt32() const

Returns the 32-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit unsigned integer).<br/>

### uint64_t getUInt64() const

Returns the 64-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit unsigned integer).<br/>

### int8_t getInt8() const

Returns the 8-bit integer value of this variant (it throws an exception if the variant is not an 8-bit integer).<br/>

### int16_t getInt16() const

Returns the 16-bit integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit integer).<br/>

### int32_t getInt32() const

Returns the 32-bit integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit integer).<br/>

### int64_t getInt64() const

Returns the 64-bit integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit integer).<br/>

### FILETIME getFileTime() const

Returns the FILETIME value of this variant (it throws an exception if the variant is not a filetime).<br/>

### [time_type](./bit7z) getTimePoint() const

Returns the FILETIME value of this variant converted to std::time_point (it throws an exception if the variant is not a filetime).<br/>

### [tstring](./bit7z) toString() const

Returns the value of this variant converted from any supported type to [std::wstring](https://en.cppreference.com/w/cpp/string/basic_string).<br/>

### bool isEmpty() const noexcept

Returns a boolean value indicating whether the variant is empty.<br/>

### bool isBool() const noexcept

Returns a boolean value indicating whether the variant is a boolean value.<br/>

### bool isString() const noexcept

Returns a boolean value indicating whether the variant is a string.<br/>

### bool isUInt8() const noexcept

Returns a boolean value indicating whether the variant is an 8-bit unsigned integer.<br/>

### bool isUInt16() const noexcept

Returns a boolean value indicating whether the variant is an 8 or 16-bit unsigned integer.<br/>

### bool isUInt32() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16 or 32-bit unsigned integer.<br/>

### bool isUInt64() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16, 32 or 64-bit unsigned integer.<br/>

### bool isInt8() const noexcept

Returns a boolean value indicating whether the variant is an 8-bit integer.<br/>

### bool isInt16() const noexcept

Returns a boolean value indicating whether the variant is an 8 or 16-bit integer.<br/>

### bool isInt32() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16 or 32-bit integer.<br/>

### bool isInt64() const noexcept

Returns a boolean value indicating whether the variant is an 8, 16, 32 or 64-bit integer.<br/>

### bool isFileTime() const noexcept

Returns a boolean value indicating whether the variant is a FILETIME structure.<br/>

### [BitPropVariantType](./bit7z) type() const

Returns the BitPropVariantType of this variant.<br/>

### void clear() noexcept

Clears the current value of the variant object.<br/>
