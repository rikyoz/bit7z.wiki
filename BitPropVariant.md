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
|  | [BitPropVariant](#bitpropvariant-bitpropvariant-other-)( BitPropVariant &&other ) |
|  | [BitPropVariant](#bitpropvariant-bool-value-)( bool value ) |
|  | [BitPropVariant](#bitpropvariant-const-wchar_t-value-)( const wchar_t *value ) |
|  | [BitPropVariant](#bitpropvariant-const-wstring-value-)( const wstring &value ) |
|  | [BitPropVariant](#bitpropvariant-uint8_t-value-)( uint8_t value ) |
|  | [BitPropVariant](#bitpropvariant-uint16_t-value-)( uint16_t value ) |
|  | [BitPropVariant](#bitpropvariant-uint32_t-value-)( uint32_t value ) |
|  | [BitPropVariant](#bitpropvariant-uint64_t-value-)( uint64_t value ) |
|  | [BitPropVariant](#bitpropvariant-int8_t-value-)( int8_t value ) |
|  | [BitPropVariant](#bitpropvariant-int16_t-value-)( int16_t value ) |
|  | [BitPropVariant](#bitpropvariant-int32_t-value-)( int32_t value ) |
|  | [BitPropVariant](#bitpropvariant-int64_t-value-)( int64_t value ) |
|  | [BitPropVariant](#bitpropvariant-const-filetime-value-)( const FILETIME &value ) |
|  | [~BitPropVariant](#bitpropvariant)() |
| BitPropVariant & | [operator=](#bitpropvariant--operator-const-bitpropvariant-other-)( const BitPropVariant &other ) |
| BitPropVariant & | [operator=](#bitpropvariant--operator-bitpropvariant-other-)( BitPropVariant &&other ) |
| BitPropVariant & | [operator=](#bitpropvariant--operator-const-t-value-)( const T &value ) |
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
| bool | [isBool](#bool-isbool-const)() const |
| bool | [isString](#bool-isstring-const)() const |
| bool | [isUInt8](#bool-isuint8-const)() const |
| bool | [isUInt16](#bool-isuint16-const)() const |
| bool | [isUInt32](#bool-isuint32-const)() const |
| bool | [isUInt64](#bool-isuint64-const)() const |
| bool | [isInt8](#bool-isint8-const)() const |
| bool | [isInt16](#bool-isint16-const)() const |
| bool | [isInt32](#bool-isint32-const)() const |
| bool | [isInt64](#bool-isint64-const)() const |
| bool | [isFiletime](#bool-isfiletime-const)() const |
| BitPropVariantType | [type](#bitpropvarianttype-type-const)() const |
| void | [clear](#void-clear)() |


## Member Function Documentation

#### BitPropVariant()
Constructs an empty BitPropVariant object.

<br/>

#### BitPropVariant( const [BitPropVariant](./BitPropVariant) &other )
Copy constructs this BitPropVariant from another one.

<br/>

#### BitPropVariant( [BitPropVariant](./BitPropVariant) &&other )
Move constructs this BitPropVariant from another one.

<br/>

#### BitPropVariant( bool value )
Constructs a boolean BitPropVariant.

<br/>

#### BitPropVariant( const wchar_t *value )
Constructs a string BitPropVariant from a null-terminated C wide string.

<br/>

#### BitPropVariant( const [wstring](http://www.cplusplus.com/reference/string/wstring/) &value )
Constructs a string BitPropVariant from a wstring.

<br/>

#### BitPropVariant( uint8_t value )
Constructs a 8-bit unsigned integer BitPropVariant.

<br/>

#### BitPropVariant( uint16_t value )
Constructs a 16-bit unsigned integer BitPropVariant.

<br/>

#### BitPropVariant( uint32_t value )
Constructs a 32-bit unsigned integer BitPropVariant.

<br/>

#### BitPropVariant( uint64_t value )
Constructs a 64-bit unsigned integer BitPropVariant.

<br/>

#### BitPropVariant( int8_t value )
Constructs a 8-bit integer BitPropVariant.

<br/>

#### BitPropVariant( int16_t value )
Constructs a 16-bit integer BitPropVariant.

<br/>

#### BitPropVariant( int32_t value )
Constructs a 32-bit integer BitPropVariant.

<br/>

#### BitPropVariant( int64_t value )
Constructs a 64-bit integer BitPropVariant.

<br/>

#### BitPropVariant( const FILETIME &value )
Constructs a FILETIME BitPropVariant.

<br/>

#### ~BitPropVariant()
BitPropVariant destructor.

**Note:** This is not virtual, in order to maintain the same memory layout of the base struct! 

<br/>

#### [BitPropVariant](./BitPropVariant) & operator=( const [BitPropVariant](./BitPropVariant) &other )
Copy assignment operator.

Returns a reference to *this object (with the copied values from other). 

<br/>

#### [BitPropVariant](./BitPropVariant) & operator=( [BitPropVariant](./BitPropVariant) &&other )
Move assignment operator.

Returns a reference to *this object (with the moved values from other). 

<br/>

#### [BitPropVariant](./BitPropVariant) & operator=( const T &value )
Assignment operator.

**Note:** this will work only for T types for which a BitPropVariant constructor is defined!

Returns a reference to *this object having the value as new variant value 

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

#### bool isBool() const
Returns true if this variant is a boolean, false otherwise. 

<br/>

#### bool isString() const
Returns true if this variant is a string, false otherwise. 

<br/>

#### bool isUInt8() const
Returns true if this variant is an 8-bit unsigned integer, false otherwise. 

<br/>

#### bool isUInt16() const
Returns true if this variant is an 8 or 16-bit unsigned integer, false otherwise. 

<br/>

#### bool isUInt32() const
Returns true if this variant is an 8, 16 or 32-bit unsigned integer, false otherwise. 

<br/>

#### bool isUInt64() const
Returns true if this variant is an 8, 16, 32 or 64-bit unsigned integer, false otherwise. 

<br/>

#### bool isInt8() const
Returns true if this variant is an 8-bit integer, false otherwise. 

<br/>

#### bool isInt16() const
Returns true if this variant is an 8 or 16-bit integer, false otherwise. 

<br/>

#### bool isInt32() const
Returns true if this variant is an 8, 16 or 32-bit integer, false otherwise. 

<br/>

#### bool isInt64() const
Returns true if this variant is an 8, 16, 32 or 64-bit integer, false otherwise. 

<br/>

#### bool isFiletime() const
Returns true if this variant is a FILETIME structure, false otherwise. 

<br/>

#### [BitPropVariantType](./bit7z) type() const
Returns the BitPropVariantType of this variant. 

<br/>

#### void clear()
Clears the current value of the variant object.

<br/>

