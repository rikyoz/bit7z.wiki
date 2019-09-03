The BitInOutFormat class specifies a format available for creating new archives and extract old ones. 
Usually, the user of the library should not create new formats and, instead, use the ones provided by the BitFormat namespace 



```cpp
#include "bitformat.hpp"
```

_inherits from **[BitInFormat](./BitInFormat)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitInOutFormat](#bitinoutformat-unsigned-char-value-const-wstring-ext-bitcompressionmethod-defaultmethod-featuresset-features-)( unsigned char value, const wstring &ext, BitCompressionMethod defaultMethod, FeaturesSet features ) |
| const wstring & | [extension](#const-wstring--extension-const)() const |
| const FeaturesSet | [features](#const-featuresset-features-const)() const |
| bool | [hasFeature](#bool-hasfeature-formatfeatures-feature--const)( FormatFeatures feature ) const |
| BitCompressionMethod | [defaultMethod](#bitcompressionmethod-defaultmethod-const)() const |
| int | [value](#int-value-const)() const |
| const GUID | [guid](#const-guid-guid-const)() const |
| bool | [operator==](#bool-operator-bitinformat-const-other--const)( BitInFormat const &other ) const |
| bool | [operator!=](#bool-operator-bitinformat-const-other--const)( BitInFormat const &other ) const |


## Member Function Documentation

#### BitInOutFormat( unsigned char value, const [wstring](http://www.cplusplus.com/reference/string/wstring/) &ext, [BitCompressionMethod](./bit7z) defaultMethod, [FeaturesSet](./bit7z) features )
Constructs a BitInOutFormat object with a id value, an extension and a set of supported features.

<br/>

#### const [wstring](http://www.cplusplus.com/reference/string/wstring/) & extension() const
Returns the default file estension of the archive format 

<br/>

#### const [FeaturesSet](./bit7z) features() const
Returns the bitset of the features supported by the format 

<br/>

#### bool hasFeature( [FormatFeatures](./bit7z) feature ) const
Checks if the format has a specific feature (see FormatFeatures enum)

Returns true if the format has the feature, false otherwise 

<br/>

#### [BitCompressionMethod](./bit7z) defaultMethod() const
Returns the default compression method of the archive format. 

<br/>

#### int value() const
Returns the value of the format in the 7z SDK. 

<br/>

#### const GUID guid() const
Returns the GUID that identifies the file format in the 7z SDK. 

<br/>

#### bool operator==( [BitInFormat](./BitInFormat) const &other ) const
Returns true if this format is equal to "other". 

<br/>

#### bool operator!=( [BitInFormat](./BitInFormat) const &other ) const
Returns true if this format is not equal to "other". 

<br/>

