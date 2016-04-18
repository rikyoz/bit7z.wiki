# BitInOutFormat class

The BitInOutFormat class specifies the formats available for creating new archives and extract old ones. 

~~~~{.cpp}
#include "bitformat.hpp"
~~~~

**inherits from BitInFormat**

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
| const wstring & | [extension](#const-wstring-extension-const)(  ) const  |
| const bitset< FEATURES_COUNT > | [features](#const-bitset-features_count--features-const)(  ) const  |
| bool | [hasFeature](#bool-hasfeatureformatfeatures-feature-const)( FormatFeatures feature ) const  |
| int | [value](#int-value-const)(  ) const  |
| bool | [operator==](#bool-operatorbitinformat-const-other-const)( BitInFormat const &other ) const  |
| bool | [operator!=](#bool-operator!bitinformat-const-other-const)( BitInFormat const &other ) const  |
| const GUID | [guid](#const-guid-guid-const)(  ) const  |

## Member Function Documentation

