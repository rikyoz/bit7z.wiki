Abstract class representing a generic archive opener. 

```cpp
#include "bitarchiveopener.hpp"
```

_inherits from **[BitArchiveHandler](./BitArchiveHandler)**_.

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [BitArchiveOpener](#bitarchiveopener-const-bit7zlibrary-lib-const-bitinformat-format-)( const Bit7zLibrary &lib, const BitInFormat &format ) |
|  | [~BitArchiveOpener](#pure-virtual-bitarchiveopener)() |
| const BitInFormat & | [extractionFormat](#const-bitinformat--extractionformat)() |


## Member Function Documentation

#### BitArchiveOpener( const [Bit7zLibrary](./Bit7zLibrary) &lib, const [BitInFormat](./BitInFormat) &format )
<br/>

#### [pure virtual] ~BitArchiveOpener()
<br/>

#### const [BitInFormat](./BitInFormat) & extractionFormat()
Returns the archive format used by the archive opener. 

<br/>

