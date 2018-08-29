The BitPropVariant struct is a light extension to the WinAPI PROPVARIANT struct providing useful getters.

```cpp
#include "bitpropvariant.hpp"
```

_inherits from **PROPVARIANT**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitPropVariant](#bitpropvariant)() |
|  | [BitPropVariant](#bitpropvariant-const-bitpropvariant-other-)( const BitPropVariant &other ) |
|  | [BitPropVariant](#bitpropvariant-bitpropvariant-other--noexcept)( BitPropVariant &&other ) NOEXCEPT |
|  | [~BitPropVariant](#virtual-bitpropvariant)() |
|  | [operator=](#operator-const-bitpropvariant-other--noexcept)( const BitPropVariant &other ) NOEXCEPT |
|  | [operator=](#operator-bitpropvariant-other--noexcept)( BitPropVariant &&other ) NOEXCEPT |
| bool | [getBool](#bool-getbool-const)() const |
| wstring | [getString](#wstring-getstring-const)() const |
| uint8_t | [getUInt8](#uint8_t-getuint8-const)() const |
| uint16_t | [getUInt16](#uint16_t-getuint16-const)() const |
| uint32_t | [getUInt32](#uint32_t-getuint32-const)() const |
| uint64_t | [getUInt64](#uint64_t-getuint64-const)() const |
| int8_t | [getInt8](#int8_t-getint8-const)() const |
| int16_t | [getInt16](#int16_t-getint16-const)() const |
| int32_t | [getInt32](#int32_t-getint32-const)() const |
| int64_t | [getInt64](#int64_t-getint64-const)() const |
| FILETIME | [getFiletime](#filetime-getfiletime-const)() const |
| wstring | [toString](#wstring-tostring-const)() const |
| bool | [isEmpty](#bool-isempty-const)() const |
| BitPropVariantType | [type](#bitpropvarianttype-type-const)() const |


## Member Function Documentation

#### BitPropVariant()
Constructs an empty BitPropVariant object.

<br/>

#### BitPropVariant( const BitPropVariant &other )
Copy constructs this BitPropVariant from another one.

<br/>

#### BitPropVariant( BitPropVariant &&other ) NOEXCEPT
Move constructs this BitPropVariant from another one.

<br/>

#### [virtual] ~BitPropVariant()
BitPropVariant destructor.

<br/>

#### operator=( const BitPropVariant &other ) NOEXCEPT
Copy assignment operator.

Returns a reference to *this object (with the copied values from other).

<br/>

#### operator=( BitPropVariant &&other ) NOEXCEPT
Move assignment operator.

Returns a reference to *this object (with the moved values from other).

<br/>

#### bool getBool() const
Returns the boolean value of this variant (it throws an expcetion if the variant is not a boolean).

<br/>

#### wstring getString() const
Returns the string value of this variant (it throws an exception if the variant is not a string).

<br/>

#### uint8_t getUInt8() const
Returns the 8-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8-bit unsigned integer).

<br/>

#### uint16_t getUInt16() const
Returns the 16-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit unsigned integer).

<br/>

#### uint32_t getUInt32() const
Returns the 32-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit unsigned integer).

<br/>

#### uint64_t getUInt64() const
Returns the 64-bit unsigned integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit unsigned integer).

<br/>

#### int8_t getInt8() const
Returns the 8-bit integer value of this variant (it throws an exception if the variant is not an 8-bit integer).

<br/>

#### int16_t getInt16() const
Returns the 16-bit integer value of this variant (it throws an exception if the variant is not an 8 or 16-bit integer).

<br/>

#### int32_t getInt32() const
Returns the 32-bit integer value of this variant (it throws an exception if the variant is not an 8, 16 or 32-bit integer).

<br/>

#### int64_t getInt64() const
Returns the 64-bit integer value of this variant (it throws an exception if the variant is not an 8, 16, 32 or 64-bit integer).

<br/>

#### FILETIME getFiletime() const
Returns the FILETIME value of this variant (it throws an exception if the variant is not a filetime).

<br/>

#### wstring toString() const
Returns the the value of this variant converted from any supported type to std::wstring.

<br/>

#### bool isEmpty() const
Returns true if this variant is empty, false otherwise.

<br/>

#### [BitPropVariantType](./bit7z) type() const
Returns the BitPropVariantType of this variant.

<br/>

