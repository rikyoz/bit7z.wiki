The BitInFormat class specifies an extractable archive format. 
Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace 


~~~~{.cpp}
#include "bitformat.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitInFormat](#bitinformat-unsigned-char-value-)( unsigned char value ) |
| int | [value](#int-value-const)() const  |
| const GUID | [guid](#const-guid-guid-const)() const  |
| bool | [operator==](#bool-operator-bitinformat-const-other--const)( BitInFormat const &other ) const  |
| bool | [operator!=](#bool-operator-bitinformat-const-other--const)( BitInFormat const &other ) const  |

## Member Function Documentation

#### [BitInFormat](./BitInFormat)( unsigned char value )
Constructs a BitInFormat object with the id value used by the 7z SDK.

<br/>
#### int value() const 
Returns the value of the format in the 7z SDK 

<br/>
#### const GUID guid() const 
Returns the GUID that identifies the file format in the 7z SDK 

<br/>
#### bool operator==( [BitInFormat](./BitInFormat) const &other ) const 
Returns true if this format is equal to "other" 

<br/>
#### bool operator!=( [BitInFormat](./BitInFormat) const &other ) const 
Returns true if this format is not equal to "other" 

<br/>
