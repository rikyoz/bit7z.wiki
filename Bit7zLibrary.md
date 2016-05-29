The Bit7zLibrary class allows the access to the basic functionalities provided by the 7z DLLs. 

~~~~{.cpp}
#include "bit7zlibrary.hpp"
~~~~

## List of all members

### Public Members
| Return type | Name     |
|------------:|----------|
|  | [Bit7zLibrary](#bit7zlibrary-const-stdwstring-dll_pathdefault_dll-)( const std::wstring &dll_path=DEFAULT_DLL ) |
|  | [~Bit7zLibrary](#virtual-bit7zlibrary)() |
| void | [createArchiveObject](#void-createarchiveobject-const-guid-format_id-const-guid-interface_id-void-out_object--const)( const GUID *format_ID, const GUID *interface_ID, void **out_object ) const  |

## Member Function Documentation

#### [Bit7zLibrary](./Bit7zLibrary)( const std::<a href="http://www.cplusplus.com/reference/string/wstring/" target="_blank">wstring</a> &dll_path=DEFAULT_DLL )
Constructs a Bit7zLibrary object using the path of the wanted 7zip DLL.

By default, it searches a 7z.dll in the same path of the application.

<br/>
#### virtual ~[Bit7zLibrary](./Bit7zLibrary)()
Destructs the Bit7zLibrary object, freeing the loaded dynamic-link library (DLL) module.

<br/>
#### void createArchiveObject( const GUID *format_ID, const GUID *interface_ID, void **out_object ) const 
Initiates the object needed to create a new archive or use an old one.

**Note:** In previous versions of bit7z (v1.x) this method was private, but from 2.x it was made public, in order to improve code reuse in the classes that operate with it (friendship would have added more header dependencies).
See *openArchive* (bitexctractor.cpp, bitmemextractor.cpp) and *initOutArchive* (util.cpp) functions.

<br/>
