The BitInOutFormat class specifies a format available for creating new archives and extract old ones. 


```cpp
#include "bitformat.hpp"
```

_inherits from **[BitInFormat](./BitInFormat)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitInOutFormat](#bitinoutformat-unsigned-char-value-const-wstring-ext-bitset-features_count--features-)( unsigned char value, const wstring &ext, bitset< FEATURES_COUNT > features ) |
| const wstring & | [extension](#const-wstring--extension-const)() const |
| const bitset< FEATURES_COUNT > | [features](#const-bitset-features_count--features-const)() const |
| bool | [hasFeature](#bool-hasfeature-formatfeatures-feature--const)( FormatFeatures feature ) const |


## Member Function Documentation

#### BitInOutFormat( unsigned char value, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &ext, [bitset](http://www.cplusplus.com/reference/bitset/bitset/)< FEATURES_COUNT > features )
Constructs a BitInOutFormat object with a id value, an extension and a set of supported features.

<br/>

#### const [wstring](http://www.cplusplus.com/reference/string/wstring/) & extension() const
Returns the default file estension of the archive format 

<br/>

#### const [bitset](http://www.cplusplus.com/reference/bitset/bitset/)< FEATURES_COUNT > features() const
Returns the bitset of the features supported by the format 

<br/>

#### bool hasFeature( [FormatFeatures](./bit7z) feature ) const
Checks if the format has a specific feature (see FormatFeatures enum)

Returns true if the format has the feature, false otherwise 

<br/>

