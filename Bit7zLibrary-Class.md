The Bit7zLibrary class allows the access to the basic functionalities provided by the 7z DLLs.

    #include "bitformat.hpp"

## List of all members

### Public Members
|             | Name                                                                                                |
|------------:|-----------------------------------------------------------------------------------------------------|
|             | [Bit7zLibrary]()( const std::wstring& dll_path = DEFAULT_DLL )                                      |
| virtual     | [~Bit7zLibrary]()()                                                                                 |
| void        | [createArchiveObject]()( const GUID* format_ID, const GUID* interface_ID, void** out_object ) const |

## Member Function Documentation

#### Bit7zLibrary::Bit7zLibrary( const [std::wstring](http://www.cplusplus.com/reference/string/wstring/)& dll_path )
Constructs a Bit7zLibrary object using the path of the wanted 7zip DLL.
By default, it searches a 7z.dll in the same path of the application.

<br/>
#### Bit7zLibrary::~Bit7zLibrary()
Destroys the object.

<br/>
#### void Bit7zLibrary::createArchiveObject( const GUID* format_ID, const GUID* interface_ID, void** out_object ) const

