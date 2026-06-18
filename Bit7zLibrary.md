The [Bit7zLibrary](./Bit7zLibrary) class allows accessing the basic functionalities provided by the 7z DLLs.

```cpp
#include <bit7z/bit7zlibrary.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [Bit7zLibrary](#bit7zlibrary-const-tstring-librarypath--kdefaultlibrary-)( const tstring& libraryPath = kDefaultLibrary ) |
|  | [~Bit7zLibrary](#bit7zlibrary--default)() = default |
| void | [setLargePageMode](#void-setlargepagemode)() |
| void | [useLargePages](#void-uselargepages-const)() const |

## Member Function Documentation

### Bit7zLibrary( const [tstring](./bit7z#typedef-tstring)& libraryPath = kDefaultLibrary )

Constructs a Bit7zLibrary object by loading the specified 7zip shared library.
By default, it searches a 7z.dll in the same path of the application.

_Parameters_:

- **libraryPath**: the path to the shared library file to be loaded.

---

### ~Bit7zLibrary() = default

Destructs the Bit7zLibrary object, freeing the loaded shared library.

---

### void setLargePageMode()

> [!WARNING]
> **Deprecated:** Since v4.1. Please use the useLargePages() method.

Set the 7-zip shared library to use large memory pages.

---

### void useLargePages() const

Set the 7-zip shared library to use large memory pages.

---
