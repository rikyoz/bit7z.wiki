The [Bit7zLibrary](./Bit7zLibrary) class allows accessing the basic functionalities provided by the 7z DLLs.

```cpp
#include <bit7z/bit7zlibrary.hpp>
```

## List of all members

### Public Members

| Return type | Name     |
|------------:|----------|
|  | [Bit7zLibrary](#bit7zlibrary-const-tstring-library_path--default_library-)( const tstring& library_path = default_library ) |
|  | [~Bit7zLibrary](#bit7zlibrary)() |
| void | [createArchiveObject](#void-createarchiveobject-const-guid-format_id-const-guid-interface_id-void-out_object--const)( const GUID* format_ID, const GUID* interface_ID, void** out_object ) const |
| void | [setLargePageMode](#void-setlargepagemode)() |

## Member Function Documentation

### Bit7zLibrary( const [tstring](./bit7z)& library_path = default_library )

Constructs a Bit7zLibrary object by loading the specified 7zip shared library.
By default, it searches a 7z.dll in the same path of the application.

_Parameters_:

- **library_path**: the path to the shared library file to be loaded.<br/>

### ~Bit7zLibrary()

Destructs the Bit7zLibrary object, freeing the loaded shared library.<br/>

### void createArchiveObject( const GUID* format_ID, const GUID* interface_ID, void** out_object ) const

Initiates the 7-zip object needed to create a new archive or use an old one.

**Note:** Usually, this method should not be called directly by users of the bit7z library.

_Parameters_:

- **format_ID**: Pointer to the GUID of the archive format (see [BitInFormat](./BitInFormat)'s guid() method).
- **interface_ID**: Pointer to the GUID of the archive interface to be requested (IID_IInArchive or IID_IOutArchive).
- **out_object**: Pointer to a CMyComPtr of an object implementing the requested interface.<br/>

### void setLargePageMode()

Set the 7-zip shared library to use large memory pages.<br/>
