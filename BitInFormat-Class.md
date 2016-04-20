# BitInFormat class

The BitInFormat class specifies an extractable archive format. 
Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace 


~~~~{.cpp}
#include "bitformat.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitInFormat](#bitinformatunsigned-char-value)( unsigned char value ) |
| int | [value](#int-value-const)(  ) const  |
| const GUID | [guid](#const-guid-guid-const)(  ) const  |
| bool | [operator==](#bool-operatorbitinformat-const-other-const)( BitInFormat const &other ) const  |
| bool | [operator!=](#bool-operator!bitinformat-const-other-const)( BitInFormat const &other ) const  |

## Member Function Documentation

#### [BitInFormat]( /BitInFormat-Class )( unsigned char value )
Constructs a BitInFormat object with the id value used by the 7z SDK.

<br/>
#### int value(  ) const 
value

<br/>
#### const GUID guid(  ) const 
guid

<br/>
#### bool operator==( [BitInFormat]( /BitInFormat-Class ) const &other ) const 
operator ==

<br/>
#### bool operator!=( [BitInFormat]( /BitInFormat-Class ) const &other ) const 
operator !=

<br/>
