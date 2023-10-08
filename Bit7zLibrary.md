The [Bit7zLibrary](./Bit7zLibrary) class allows accessing the basic functionalities provided by the 7z DLLs.

```cpp
#include <bit7z/bit7zlibrary.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [Bit7zLibrary](#bit7zlibrary-const-tstring-librarypath--kdefaultlibrary-)( const tstring& libraryPath = kDefaultLibrary ) |
|  | [~Bit7zLibrary](#bit7zlibrary)() |
| void | [setLargePageMode](#void-setlargepagemode)() |

## Member Function Documentation

### Bit7zLibrary( const [tstring](./bit7z#typedef-tstring)& libraryPath = kDefaultLibrary )

Constructs a Bit7zLibrary object by loading the specified 7zip shared library.
By default, it searches a 7z.dll in the same path of the application.

_Parameters_:

- **libraryPath**: the path to the shared library file to be loaded.<br/>

### ~Bit7zLibrary()

Destructs the Bit7zLibrary object, freeing the loaded shared library.<br/>

### void setLargePageMode()

Set the 7-zip shared library to use large memory pages.<br/>
